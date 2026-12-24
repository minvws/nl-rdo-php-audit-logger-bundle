# Audit Logger for Symfony (minvws/audit-logger-bundle)

This package extends the [minvws/audit-logger](https://github.com/minvws/nl-rdo-php-audit-logger) package and provides
a generic logging service for Symfony applications for the RDO platform. It allows to easily log events to the database,
a file, a PSR-3 logger or RabbitMQ.

## Installation

### Requirements

- PHP ^8.3
- Symfony 6, 7 or 8 (`symfony/dependency-injection`, `symfony/http-kernel` and `symfony/uid` ^6.0 | ^7.0 | ^8.0)
- Doctrine ORM ^2.0 | ^3.0 and DoctrineBundle ^2.11 | ^3.0
- [minvws/audit-logger](https://github.com/minvws/nl-rdo-php-audit-logger) ^1.1.0 (installed automatically)
- Optional: [php-amqplib/rabbitmq-bundle](https://github.com/php-amqplib/RabbitMqBundle) to use the RabbitMQ logger
- Composer

### Install

Install the package through composer:

```bash
composer require minvws/audit-logger-bundle
```

To use the RabbitMQ logger, also install the RabbitMQ bundle:

```bash
composer require php-amqplib/rabbitmq-bundle
```

### Setup

Register the bundle in `config/bundles.php` if this was not done automatically:

```php
return [
    // ...
    MinVWS\AuditLoggerBundle\AuditLoggerBundle::class => ['all' => true],
];
```

The bundle registers the Doctrine entities `MinVWS\AuditLoggerBundle\Entity\AuditEntry` and
`MinVWS\AuditLoggerBundle\Entity\EncryptedAuditEntry`, which are used by the database logger. Make sure the
corresponding tables exist in your database schema, for example by generating a Doctrine migration.

## Configuration

The package is configured under the `audit_logger` key, for example in `config/packages/audit_logger.yaml`. There is a
generic configuration for encryption:

```yaml
audit_logger:
    encryption:
        public_key:   # The public key to use for encryption
        private_key:  # The private key to use for encryption
```

The `loggers` key is required. There are currently four logging destinations available: psr, database, file and
rabbitmq. A logger is only used when it is configured and `enabled` is `true`. A full example:

```yaml
audit_logger:
    encryption:
        public_key:
        private_key:

    loggers:
        psr_logger:
            enabled: true
            encrypted: true
            log_pii: true

        doctrine_logger:
            enabled: true
            encrypted: false
            log_pii: true

        file_logger:
            enabled: true
            path: '%kernel.logs_dir%/audit.log'
            encrypted: true
            log_pii: true

        rabbitmq_logger:
            enabled: true
            producer_service: # The service id of your RabbitMQ producer
            additional_events: []
```

### PSR-3 Logger (psr_logger)

Generic PSR-3 logger that can be used to log to any PSR-3 compatible logger. It logs to the `logger` service.

Possible configuration options:

| Option    | Value type | Default | Description                                 |
| --------- | ---------- | ------- | ------------------------------------------- |
| enabled   | boolean    | false   | Enable logging                              |
| encrypted | boolean    | false   | Encrypt the log data                        |
| log_pii   | boolean    | false   | Log Personal Identifiable Information (PII) |

### Database Logger (doctrine_logger)

Log data to the database through Doctrine. Unencrypted entries are stored as `AuditEntry`, encrypted entries as
`EncryptedAuditEntry`.

Possible configuration options:

| Option    | Value type | Default | Description                                 |
| --------- | ---------- | ------- | ------------------------------------------- |
| enabled   | boolean    | false   | Enable logging                              |
| encrypted | boolean    | false   | Encrypt the log data                        |
| log_pii   | boolean    | false   | Log Personal Identifiable Information (PII) |

### File Logger (file_logger)

Log data to a file.

Possible configuration options:

| Option    | Value type | Default | Description                                                             |
| --------- | ---------- | ------- | ----------------------------------------------------------------------- |
| enabled   | boolean    | false   | Enable logging                                                          |
| path      | string     |         | Path to where log file is written, e.g. `'%kernel.logs_dir%/audit.log'` |
| encrypted | boolean    | false   | Encrypt the log data                                                    |
| log_pii   | boolean    | false   | Log Personal Identifiable Information (PII)                             |

### RabbitMQ Logger (rabbitmq_logger)

Log data to RabbitMQ. Requires `php-amqplib/rabbitmq-bundle`.

Possible configuration options:

| Option            | Value type | Default | Description                                          |
| ----------------- | ---------- | ------- | ---------------------------------------------------- |
| enabled           | boolean    | false   | Enable logging                                       |
| producer_service  | string     |         | Required. Service id of the RabbitMQ producer to use |
| routing_key       | string     | ''      | Optional routing key                                 |
| additional_events | array      | []      | Register additional event to publish                 |
| encrypted         | boolean    | false   | Encrypt the log data                                 |
| log_pii           | boolean    | false   | Log Personal Identifiable Information (PII)          |

## Usage

The bundle registers the `MinVWS\AuditLogger\AuditLogger` service, aliased as
`MinVWS\AuditLogger\AuditLoggerInterface`. Inject it and log an event:

```php
use MinVWS\AuditLogger\AuditLoggerInterface;
use MinVWS\AuditLogger\Events\Logging\UserLoginLogEvent;

public function __construct(private AuditLoggerInterface $auditLogger)
{
}

// ...

$this->auditLogger->log((new UserLoginLogEvent())
    ->asExecute()
    ->withActor($user)
    ->withData(['foo' => 'bar'])
    ->withPiiData(['bar' => 'baz'])
);
```

See [minvws/audit-logger](https://github.com/minvws/nl-rdo-php-audit-logger) for more information about events and
their options.

### Creating custom events

Creating a custom event is easy. You can create a new class that extends the
`MinVWS\AuditLogger\Events\Logging\GeneralLogEvent` class.

```php
use MinVWS\AuditLogger\Events\Logging\GeneralLogEvent;

class MyCustomEvent extends GeneralLogEvent
{
    public const EVENT_CODE = '991414';
    public const EVENT_KEY = 'my_custom_event';
}
```

## Development

The following composer scripts are available:

| Command                          | Description                                          |
| -------------------------------- | ---------------------------------------------------- |
| `composer lint`                  | Lint PHP files                                       |
| `composer checkstyle`            | Check code style using PHP_CodeSniffer               |
| `composer fixstyle`              | Fix code style using PHP_CodeSniffer                 |
| `composer checktype`             | Check code types using PHPStan                       |
| `composer update-type-baseline`  | Update the PHPStan baseline                          |
| `composer test`                  | Run PHPUnit tests                                    |
| `composer test-report`           | Run PHPUnit tests with coverage report               |
| `composer update-test-snapshots` | Update PHPUnit snapshots                             |
| `composer checkall`              | Run all checks: lint, checkstyle, checktype and test |

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/nl-rdo-php-audit-logger-bundle). For non-trivial changes, we recommend opening an issue first so
we can discuss your planned changes. This increases the chance that your pull request will be accepted.

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
