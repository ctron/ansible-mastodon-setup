# Ansible Mastodon setup

This playbook deploys Mastodon using Docker Compose, with Ansible managing the
host, reverse proxy, configuration files, data directories, migration from the
previous native install layout, and Compose reconciliation.

In order to fetch dependencies for Ansible you need to run (also after updating the repository):

```shell
make roles
```

Create an inventory file (`inventory.ini`):

```ini
[server]
159.69.3.194
```

Then you can then run the playbook:

```shell
ansible-playbook -u root -i inventory.ini install.yml
```

## Extra variables

You will most likely needs some additional variables set. You can do this with:

```shell
ansible-playbook -u root -i inventory.ini --extra-vars=@extra-vars.yaml install.yml
```

And, have a file like:

~~~yml
---
mastodon_domain: dentrassi.de
mastodon_public_hostname: mastodon.dentrassi.de

mastodon_email_sender: mastodon@dentrassi.de
mastodon_smtp_host: foo.bar.de
mastodon_smtp_port: 587
mastodon_smtp_password: bar-foo 

letsencrypt_email: my@domain.org

# generate with: docker run --rm -ti ghcr.io/mastodon/mastodon:v5.0.3 bundle exec rake secret
secret_key_base: 1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef
# generate with: docker run --rm -ti ghcr.io/mastodon/mastodon:v5.0.3 bundle exec rake secret
otp_secret: 1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef
# generate both with: docker run --rm -ti ghcr.io/mastodon/mastodon:v5.0.3 bundle exec rake mastodon:webpush:generate_vapid_key
vapid_private_key: ...
vapid_public_key: ...

# Optional. If empty, the PostgreSQL container is configured with trust auth
# inside the private Compose network.
mastodon_postgres_password: ...

# Deploy Redis alongside Mastodon in Docker Compose. Defaults to true.
mastodon_redis_enabled: true

# Optional. Retention (in days) used by the daily tootctl cleanup jobs.
# Defaults match tootctl's own defaults.
mastodon_media_retention_days: 7          # cached remote media attachments
mastodon_profile_retention_days: 7        # cached remote avatars/headers
mastodon_preview_card_retention_days: 180 # cached link preview cards

# Optional. Weekly maintenance jobs (Sunday 03:00 and 04:00). Both default to true.
mastodon_accounts_prune_enabled: true     # tootctl accounts prune
mastodon_statuses_remove_enabled: true    # tootctl statuses remove (database heavy)
mastodon_status_retention_days: 90        # unreferenced remote statuses

# Optional. Rails log level for web and sidekiq. Defaults to warn.
mastodon_rails_log_level: warn

# Optional. Retention (in seconds) of IP addresses and sessions. Defaults to one year.
mastodon_ip_retention_period: 31536000
mastodon_session_retention_period: 31536000

# Optional. Rotation of container logs.
mastodon_docker_log_max_size: 50m
mastodon_docker_log_max_file: 5

# Optional. After a deploy, remove older tags of the stack's images and dangling
# images. Other images on the host are left alone. Defaults to true.
mastodon_docker_prune_old_images: true

# Optional. Upper limit for the systemd journal on disk. Defaults to 500M.
mastodon_journald_max_use: 500M

# Optional. Incoming traffic is denied by default, except rate-limited SSH and these TCP ports.
mastodon_firewall_allowed_tcp_ports:
  - "80"
  - "443"

# Optional. User agents (case-insensitive regex) that nginx answers with 403.
mastodon_nginx_blocked_user_agents:
  - meta-externalagent
  - meta-webindexer
  - Reflectionbot
~~~

## Native to Docker migration

When the playbook sees an existing native checkout at `/home/mastodon/live/.git`
and no marker at `/opt/mastodon/.native-to-docker-migrated`, it performs a
one-time migration:

* stop and disable the native `mastodon-web`, `mastodon-streaming`, and
  `mastodon-sidekiq` services
* dump the native `mastodon` PostgreSQL database
* copy `/home/mastodon/live/public/system` to `/opt/mastodon/public/system`
* start the Docker PostgreSQL and Redis services
* restore the database into Docker PostgreSQL
* run Mastodon database migrations
* write `/opt/mastodon/.native-to-docker-migrated`

After that marker exists, rerunning the playbook skips the migration and only
reconciles the Docker Compose stack.

If Docker PostgreSQL data already exists but the marker is missing, the playbook
stops with an error instead of importing the native database again. Inspect
`/opt/mastodon` and either create the marker after verification, remove the
partial Docker state, or rerun with:

```yaml
mastodon_force_native_to_docker_migration: true
```

By default, every migration attempt creates a fresh native database dump before
restoring it into Docker PostgreSQL. To explicitly reuse
`/opt/mastodon/backups/mastodon-native.dump` during a retry, set:

```yaml
mastodon_reuse_native_database_dump: true
```

After the Docker deployment is verified, the native cron jobs and systemd unit
files can be removed with:

```yaml
mastodon_cleanup_native_after_migration: true
```

This cleanup does not delete `/home/mastodon/live` or the old PostgreSQL data.

## Wrapper repository

It might make sense to use this repository, which contains only public information, as a
git submodule, so that you can store private data into a private repository.

Then run the playbook like this:

```shell
ansible-playbook -u root -i ../inventory.ini --extra-vars=@../extra-vars.yaml install.yml
```

Or, from the root of the wrapper repository:
```shell
ansible-playbook -u root -i inventory.ini --extra-vars=@extra-vars.yaml ansible-mastodon-setup/install.yml
```

## Create your first user

Create a new user through the web-console, and then make it admin using:

```shell
cd /opt/mastodon
docker compose run --rm web bin/tootctl accounts create \
  alice \
  --email alice@example.com \
  --confirmed \
  --role admin
```

## Performing an upgrade

PostgreSQL client tools are available inside the database container; no host
PostgreSQL client installation is needed for Docker deployments. For example:

```shell
cd /opt/mastodon
docker compose exec db psql -U mastodon -d mastodon
```

  * Switch to the new version in `roles/mastodon/defaults/main.yml`
  * And then run the install playbook again

    ```shell
    ansible-playbook -u root -i inventory.ini --extra-vars=@extra-vars.yaml ansible-mastodon-setup/install.yml
    ```

    Or:

    ```shell
    ansible-playbook -u root -i ../inventory.ini --extra-vars=@../extra-vars.yaml install.yml
    ```

Back up the database before upgrading. Mastodon 4.7 includes unusually long
database migrations, which can take up to a few hours on very large servers.
The playbook pulls the configured images, runs pre-deployment migrations,
reconciles the Compose stack, and then runs post-deployment migrations.

Mastodon [5.0.0](https://github.com/mastodon/mastodon/releases/tag/v5.0.0)
requires pre- and post-deployment database migrations and a restart of all
Mastodon services, including streaming. The existing playbook performs these
steps. The official Docker images include the required Ruby 4.0, Node 24, and
compiled assets; the configured Redis 8 meets the new Redis 7.2 minimum.
If using external Redis, ensure it is version 7.2 or newer before upgrading.

For upgrades from releases older than 4.7, upgrade to 4.7 first if you need
zero-downtime database migrations, and review the skipped release notes.
