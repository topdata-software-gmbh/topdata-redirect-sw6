---
filename: "_ai/backlog/active/260701_1700__IMPLEMENTATION_PLAN__new-plugin-rebuild.md"
title: "Phase 2: New Topdata Redirect SW6 Plugin — Complete Rebuild"
createdAt: 2026-07-01 17:00
updatedAt: 2026-07-01 17:30
status: draft
priority: critical
tags: [rebuild, redirect, groups, regex, import, admin-ui, redis, hit-counting]
estimatedComplexity: complex
documentType: IMPLEMENTATION_PLAN
---

# Phase 2: New Topdata Redirect SW6 Plugin — Complete Rebuild

## Problem

The legacy `ScopPlatformRedirecter` plugin (scope01 GmbH) has several architectural limitations:

1. **Flat redirect list** — all redirects are at the same level with no grouping or ordering concept
2. **No priority pipeline** — exact-match redirects and regex fallback cannot be interleaved
3. **No extensibility** — adding new redirect types (e.g., successor products) requires schema changes
4. **Cumbersome import/export** — relies on Shopware's generic import/export profiles
5. **No drag-and-drop ordering** in the admin UI

The Phase 1 hotfix (regex fallback via config.xml) is running in production. Now we must replace the entire plugin with a clean, extensible architecture.

## Solution

A new Shopware 6.7 plugin (`TopdataRedirectSW6`) with a four-entity data model:

```
RedirectGroup (priority=N)     RegexRule (priority=N)     SuccessorRedirect (priority=N)
    └── Redirect (exact)            (standalone)               (old product → new product)
```

- **RedirectGroup**: A priority-ordered container for exact-match redirects.
- **Redirect**: An individual exact sourceUrl → targetUrl mapping, belonging to a group.
- **RegexRule**: A standalone regex-based redirect rule — peer of RedirectGroup at the same priority level.
- **SuccessorRedirect**: Maps an old product number to a new product. When matched, dynamically resolves the new product's SEO URL and redirects there.

The **unified pipeline** merges RedirectGroups and RegexRules sorted by priority, then iterates to find the first match.

The plugin decorates `Shopware\Core\Framework\Routing\CanonicalRedirectService` (same integration point as the old plugin) and includes:
- Full admin UI (Vue.js) with drag-and-drop reordering
- CLI commands for import/export and management
- Migration path from the old `ScopPlatformRedirecter` plugin
- Optional Redis-based rule hit counting with a dedicated CLI stats command

## Project Environment

- **Project**: TopdataRedirectSW6 (new SW 6.7 Plugin)
- **Backend root**: `src/`
- **PHP Version**: 8.2+
- **Shopware Version**: ~6.7.4
- **Namespace**: `Topdata\TopdataRedirectSW6\`
- **Conventions**: Topdata foundation (CliLogger, constructor promotion, PHP 8 attributes)
- **Testing**: PHPUnit 11.x

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│  CanonicalRedirectServiceDecorator                          │
│  (decorates Shopware\Core\Framework\Routing\Canonical...    │
│                                                             │
│  getRedirect(Request):                                       │
│    1. Exclude admin/api/widgets paths                        │
│    2. Fetch all enabled RedirectGroups (with Redirects)     │
│    3. Fetch all enabled RegexRules                          │
│    4. Fetch all enabled SuccessorRedirects                  │
│    5. Merge by priority ASC                                  │
│    6. Iterate pipeline:                                      │
│       - Group → check each Redirect (exact URL match)       │
│       - Regex → preg_match + preg_replace                   │
│       - Successor → extract product number → resolve SEO    │
│    7. First match → RedirectResponse                         │
│    8. No match → parent::getRedirect() (SW6 default)        │
└─────────────────────────────────────────────────────────────┘

Tables:
  tdr_redirect_group       ← 1:N →  tdr_redirect
  tdr_regex_rule                     (standalone, same level as group)
  tdr_successor_redirect             (standalone, same level as group)
```

---

## Phase Breakdown

### Phase 2.1: Foundation & Data Layer

#### Files to create:

| # | File | Purpose |
|---|------|---------|
| 1 | `src/Migration/Migration1748764800CreateRedirectGroup.php` | Create `tdr_redirect_group` table |
| 2 | `src/Migration/Migration1748764801CreateRedirect.php` | Create `tdr_redirect` table |
| 3 | `src/Migration/Migration1748764802CreateRegexRule.php` | Create `tdr_regex_rule` table |
| 4 | `src/Entity/RedirectGroup/RedirectGroupEntity.php` | Entity class |
| 5 | `src/Entity/RedirectGroup/RedirectGroupDefinition.php` | Entity definition |
| 6 | `src/Entity/RedirectGroup/RedirectGroupCollection.php` | Collection class |
| 7 | `src/Entity/Redirect/RedirectEntity.php` | Entity class |
| 8 | `src/Entity/Redirect/RedirectDefinition.php` | Entity definition |
| 9 | `src/Entity/Redirect/RedirectCollection.php` | Collection class |
| 10 | `src/Entity/RegexRule/RegexRuleEntity.php` | Entity class |
| 11 | `src/Entity/RegexRule/RegexRuleDefinition.php` | Entity definition |
| 12 | `src/Entity/RegexRule/RegexRuleCollection.php` | Collection class |
| 13 | `src/Resources/config/services.xml` | [MODIFY] Register entity definitions + decorator |
| 14 | `src/TopdataRedirectSW6.php` | [MODIFY] Plugin lifecycle (install, uninstall) |

---

#### [NEW FILE] `src/Migration/Migration1748764800CreateRedirectGroup.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Migration;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Migration\MigrationStep;

class Migration1748764800CreateRedirectGroup extends MigrationStep
{
    public function getCreationTimestamp(): int
    {
        return 1748764800;
    }

    public function update(Connection $connection): void
    {
        $sql = <<<SQL
        CREATE TABLE IF NOT EXISTS `tdr_redirect_group` (
            `id` BINARY(16) NOT NULL,
            `name` VARCHAR(255) NOT NULL,
            `priority` INT NOT NULL DEFAULT 0,
            `default_http_code` INT(3) NOT NULL DEFAULT 301,
            `query_params_handling` INT(1) NOT NULL DEFAULT 0 COMMENT '0=consider, 1=ignore, 2=transfer',
            `enabled` TINYINT(1) NOT NULL DEFAULT 1,
            `sales_channel_id` BINARY(16) DEFAULT NULL,
            `created_at` DATETIME(3) NOT NULL,
            `updated_at` DATETIME(3) DEFAULT NULL,
            PRIMARY KEY (`id`),
            KEY `idx_priority` (`priority`),
            KEY `idx_enabled` (`enabled`),
            CONSTRAINT `fk_group_sales_channel` FOREIGN KEY (`sales_channel_id`)
                REFERENCES `sales_channel` (`id`) ON DELETE SET NULL ON UPDATE CASCADE
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
SQL;
        $connection->executeStatement($sql);
    }

    public function updateDestructive(Connection $connection): void
    {
    }
}
```

---

#### [NEW FILE] `src/Migration/Migration1748764801CreateRedirect.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Migration;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Migration\MigrationStep;

class Migration1748764801CreateRedirect extends MigrationStep
{
    public function getCreationTimestamp(): int
    {
        return 1748764801;
    }

    public function update(Connection $connection): void
    {
        $sql = <<<SQL
        CREATE TABLE IF NOT EXISTS `tdr_redirect` (
            `id` BINARY(16) NOT NULL,
            `group_id` BINARY(16) NOT NULL,
            `source_url` VARCHAR(1000) NOT NULL,
            `target_url` VARCHAR(1000) DEFAULT NULL,
            `http_code` INT(3) DEFAULT NULL COMMENT 'Overrides group default_http_code if set',
            `enabled` TINYINT(1) NOT NULL DEFAULT 1,
            `created_at` DATETIME(3) NOT NULL,
            `updated_at` DATETIME(3) DEFAULT NULL,
            PRIMARY KEY (`id`),
            KEY `idx_group_id` (`group_id`),
            KEY `idx_enabled` (`enabled`),
            CONSTRAINT `fk_redirect_group` FOREIGN KEY (`group_id`)
                REFERENCES `tdr_redirect_group` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
SQL;
        $connection->executeStatement($sql);
    }

    public function updateDestructive(Connection $connection): void
    {
    }
}
```

---

#### [NEW FILE] `src/Migration/Migration1748764802CreateRegexRule.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Migration;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Migration\MigrationStep;

class Migration1748764802CreateRegexRule extends MigrationStep
{
    public function getCreationTimestamp(): int
    {
        return 1748764802;
    }

    public function update(Connection $connection): void
    {
        $sql = <<<SQL
        CREATE TABLE IF NOT EXISTS `tdr_regex_rule` (
            `id` BINARY(16) NOT NULL,
            `name` VARCHAR(255) NOT NULL,
            `regex` VARCHAR(2000) NOT NULL,
            `replacement` VARCHAR(2000) NOT NULL,
            `http_code` INT(3) NOT NULL DEFAULT 301,
            `priority` INT NOT NULL DEFAULT 0 COMMENT 'Same level as group.priority in pipeline',
            `query_params_handling` INT(1) NOT NULL DEFAULT 0 COMMENT '0=consider, 1=ignore, 2=transfer',
            `enabled` TINYINT(1) NOT NULL DEFAULT 1,
            `sales_channel_id` BINARY(16) DEFAULT NULL,
            `created_at` DATETIME(3) NOT NULL,
            `updated_at` DATETIME(3) DEFAULT NULL,
            PRIMARY KEY (`id`),
            KEY `idx_priority` (`priority`),
            KEY `idx_enabled` (`enabled`),
            CONSTRAINT `fk_regex_sales_channel` FOREIGN KEY (`sales_channel_id`)
                REFERENCES `sales_channel` (`id`) ON DELETE SET NULL ON UPDATE CASCADE
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
SQL;
        $connection->executeStatement($sql);
    }

    public function updateDestructive(Connection $connection): void
    {
    }
}
```

---

#### [NEW FILE] `src/Entity/RedirectGroup/RedirectGroupEntity.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectGroup;

use Shopware\Core\Framework\DataAbstractionLayer\Entity;
use Shopware\Core\Framework\DataAbstractionLayer\EntityIdTrait;
use Shopware\Core\System\SalesChannel\SalesChannelEntity;
use Topdata\TopdataRedirectSW6\Entity\Redirect\RedirectCollection;

class RedirectGroupEntity extends Entity
{
    use EntityIdTrait;

    protected string $name;
    protected int $priority = 0;
    protected int $defaultHttpCode = 301;
    protected int $queryParamsHandling = 0;
    protected bool $enabled = true;
    protected ?string $salesChannelId = null;
    protected ?SalesChannelEntity $salesChannel = null;
    protected ?RedirectCollection $redirects = null;

    public function getName(): string { return $this->name; }
    public function setName(string $name): void { $this->name = $name; }

    public function getPriority(): int { return $this->priority; }
    public function setPriority(int $priority): void { $this->priority = $priority; }

    public function getDefaultHttpCode(): int { return $this->defaultHttpCode; }
    public function setDefaultHttpCode(int $defaultHttpCode): void { $this->defaultHttpCode = $defaultHttpCode; }

    public function getQueryParamsHandling(): int { return $this->queryParamsHandling; }
    public function setQueryParamsHandling(int $queryParamsHandling): void { $this->queryParamsHandling = $queryParamsHandling; }

    public function isEnabled(): bool { return $this->enabled; }
    public function setEnabled(bool $enabled): void { $this->enabled = $enabled; }

    public function getSalesChannelId(): ?string { return $this->salesChannelId; }
    public function setSalesChannelId(?string $salesChannelId): void { $this->salesChannelId = $salesChannelId; }

    public function getSalesChannel(): ?SalesChannelEntity { return $this->salesChannel; }
    public function setSalesChannel(?SalesChannelEntity $salesChannel): void { $this->salesChannel = $salesChannel; }

    public function getRedirects(): ?RedirectCollection { return $this->redirects; }
    public function setRedirects(?RedirectCollection $redirects): void { $this->redirects = $redirects; }
}
```

---

#### [NEW FILE] `src/Entity/RedirectGroup/RedirectGroupDefinition.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectGroup;

use Shopware\Core\Framework\DataAbstractionLayer\EntityDefinition;
use Shopware\Core\Framework\DataAbstractionLayer\Field\BoolField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\FkField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\ApiAware;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\PrimaryKey;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\Required;
use Shopware\Core\Framework\DataAbstractionLayer\Field\IdField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\IntField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\ManyToOneAssociationField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\OneToManyAssociationField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\StringField;
use Shopware\Core\Framework\DataAbstractionLayer\FieldCollection;
use Shopware\Core\System\SalesChannel\SalesChannelDefinition;
use Topdata\TopdataRedirectSW6\Entity\Redirect\RedirectDefinition;

class RedirectGroupDefinition extends EntityDefinition
{
    public const ENTITY_NAME = 'tdr_redirect_group';

    public function getEntityName(): string
    {
        return self::ENTITY_NAME;
    }

    public function getCollectionClass(): string
    {
        return RedirectGroupCollection::class;
    }

    public function getEntityClass(): string
    {
        return RedirectGroupEntity::class;
    }

    protected function defineFields(): FieldCollection
    {
        return new FieldCollection([
            (new IdField('id', 'id'))->addFlags(new PrimaryKey(), new Required()),

            (new StringField('name', 'name'))->addFlags(new Required()),
            (new IntField('priority', 'priority'))->addFlags(new Required()),
            (new IntField('default_http_code', 'defaultHttpCode'))->addFlags(new Required()),
            (new IntField('query_params_handling', 'queryParamsHandling'))->addFlags(new Required()),
            (new BoolField('enabled', 'enabled')),

            (new FkField('sales_channel_id', 'salesChannelId', SalesChannelDefinition::class))
                ->addFlags(new ApiAware()),
            new ManyToOneAssociationField('salesChannel', 'sales_channel_id', SalesChannelDefinition::class, 'id', false),

            new OneToManyAssociationField('redirects', RedirectDefinition::class, 'group_id', 'id'),
        ]);
    }
}
```

---

#### [NEW FILE] `src/Entity/RedirectGroup/RedirectGroupCollection.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectGroup;

use Shopware\Core\Framework\DataAbstractionLayer\EntityCollection;

/**
 * @method void add(RedirectGroupEntity $entity)
 * @method RedirectGroupEntity|null first()
 * @method RedirectGroupEntity|null last()
 * @method RedirectGroupEntity|null get(string $key)
 */
class RedirectGroupCollection extends EntityCollection
{
    protected function getExpectedClass(): string
    {
        return RedirectGroupEntity::class;
    }
}
```

---

#### [NEW FILE] `src/Entity/Redirect/RedirectEntity.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\Redirect;

use Shopware\Core\Framework\DataAbstractionLayer\Entity;
use Shopware\Core\Framework\DataAbstractionLayer\EntityIdTrait;
use Topdata\TopdataRedirectSW6\Entity\RedirectGroup\RedirectGroupEntity;

class RedirectEntity extends Entity
{
    use EntityIdTrait;

    protected string $groupId;
    protected string $sourceUrl;
    protected ?string $targetUrl = null;
    protected ?int $httpCode = null;
    protected bool $enabled = true;
    protected ?RedirectGroupEntity $group = null;

    public function getGroupId(): string { return $this->groupId; }
    public function setGroupId(string $groupId): void { $this->groupId = $groupId; }

    public function getSourceUrl(): string { return $this->sourceUrl; }
    public function setSourceUrl(string $sourceUrl): void { $this->sourceUrl = $sourceUrl; }

    public function getTargetUrl(): ?string { return $this->targetUrl; }
    public function setTargetUrl(?string $targetUrl): void { $this->targetUrl = $targetUrl; }

    public function getHttpCode(): ?int { return $this->httpCode; }
    public function setHttpCode(?int $httpCode): void { $this->httpCode = $httpCode; }

    public function isEnabled(): bool { return $this->enabled; }
    public function setEnabled(bool $enabled): void { $this->enabled = $enabled; }

    public function getGroup(): ?RedirectGroupEntity { return $this->group; }
    public function setGroup(?RedirectGroupEntity $group): void { $this->group = $group; }
}
```

---

#### [NEW FILE] `src/Entity/Redirect/RedirectDefinition.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\Redirect;

use Shopware\Core\Framework\DataAbstractionLayer\EntityDefinition;
use Shopware\Core\Framework\DataAbstractionLayer\Field\BoolField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\FkField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\PrimaryKey;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\Required;
use Shopware\Core\Framework\DataAbstractionLayer\Field\IdField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\IntField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\ManyToOneAssociationField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\StringField;
use Shopware\Core\Framework\DataAbstractionLayer\FieldCollection;
use Topdata\TopdataRedirectSW6\Entity\RedirectGroup\RedirectGroupDefinition;

class RedirectDefinition extends EntityDefinition
{
    public const ENTITY_NAME = 'tdr_redirect';

    public function getEntityName(): string
    {
        return self::ENTITY_NAME;
    }

    public function getCollectionClass(): string
    {
        return RedirectCollection::class;
    }

    public function getEntityClass(): string
    {
        return RedirectEntity::class;
    }

    protected function defineFields(): FieldCollection
    {
        return new FieldCollection([
            (new IdField('id', 'id'))->addFlags(new PrimaryKey(), new Required()),

            (new FkField('group_id', 'groupId', RedirectGroupDefinition::class))
                ->addFlags(new Required()),
            new ManyToOneAssociationField('group', 'group_id', RedirectGroupDefinition::class, 'id', false),

            (new StringField('source_url', 'sourceUrl'))->addFlags(new Required()),
            new StringField('target_url', 'targetUrl'),
            new IntField('http_code', 'httpCode'),
            new BoolField('enabled', 'enabled'),
        ]);
    }
}
```

---

#### [NEW FILE] `src/Entity/Redirect/RedirectCollection.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\Redirect;

use Shopware\Core\Framework\DataAbstractionLayer\EntityCollection;

/**
 * @method void add(RedirectEntity $entity)
 * @method RedirectEntity|null first()
 * @method RedirectEntity|null last()
 */
class RedirectCollection extends EntityCollection
{
    protected function getExpectedClass(): string
    {
        return RedirectEntity::class;
    }
}
```

---

#### [NEW FILE] `src/Entity/RegexRule/RegexRuleEntity.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RegexRule;

use Shopware\Core\Framework\DataAbstractionLayer\Entity;
use Shopware\Core\Framework\DataAbstractionLayer\EntityIdTrait;
use Shopware\Core\System\SalesChannel\SalesChannelEntity;

class RegexRuleEntity extends Entity
{
    use EntityIdTrait;

    protected string $name;
    protected string $regex;
    protected string $replacement;
    protected int $httpCode = 301;
    protected int $priority = 0;
    protected int $queryParamsHandling = 0;
    protected bool $enabled = true;
    protected ?string $salesChannelId = null;
    protected ?SalesChannelEntity $salesChannel = null;

    public function getName(): string { return $this->name; }
    public function setName(string $name): void { $this->name = $name; }

    public function getRegex(): string { return $this->regex; }
    public function setRegex(string $regex): void { $this->regex = $regex; }

    public function getReplacement(): string { return $this->replacement; }
    public function setReplacement(string $replacement): void { $this->replacement = $replacement; }

    public function getHttpCode(): int { return $this->httpCode; }
    public function setHttpCode(int $httpCode): void { $this->httpCode = $httpCode; }

    public function getPriority(): int { return $this->priority; }
    public function setPriority(int $priority): void { $this->priority = $priority; }

    public function getQueryParamsHandling(): int { return $this->queryParamsHandling; }
    public function setQueryParamsHandling(int $queryParamsHandling): void { $this->queryParamsHandling = $queryParamsHandling; }

    public function isEnabled(): bool { return $this->enabled; }
    public function setEnabled(bool $enabled): void { $this->enabled = $enabled; }

    public function getSalesChannelId(): ?string { return $this->salesChannelId; }
    public function setSalesChannelId(?string $salesChannelId): void { $this->salesChannelId = $salesChannelId; }

    public function getSalesChannel(): ?SalesChannelEntity { return $this->salesChannel; }
    public function setSalesChannel(?SalesChannelEntity $salesChannel): void { $this->salesChannel = $salesChannel; }
}
```

---

#### [NEW FILE] `src/Entity/RegexRule/RegexRuleDefinition.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RegexRule;

use Shopware\Core\Framework\DataAbstractionLayer\EntityDefinition;
use Shopware\Core\Framework\DataAbstractionLayer\Field\BoolField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\FkField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\ApiAware;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\PrimaryKey;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\Required;
use Shopware\Core\Framework\DataAbstractionLayer\Field\IdField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\IntField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\ManyToOneAssociationField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\StringField;
use Shopware\Core\Framework\DataAbstractionLayer\FieldCollection;
use Shopware\Core\System\SalesChannel\SalesChannelDefinition;

class RegexRuleDefinition extends EntityDefinition
{
    public const ENTITY_NAME = 'tdr_regex_rule';

    public function getEntityName(): string
    {
        return self::ENTITY_NAME;
    }

    public function getCollectionClass(): string
    {
        return RegexRuleCollection::class;
    }

    public function getEntityClass(): string
    {
        return RegexRuleEntity::class;
    }

    protected function defineFields(): FieldCollection
    {
        return new FieldCollection([
            (new IdField('id', 'id'))->addFlags(new PrimaryKey(), new Required()),

            (new StringField('name', 'name'))->addFlags(new Required()),
            (new StringField('regex', 'regex'))->addFlags(new Required()),
            (new StringField('replacement', 'replacement'))->addFlags(new Required()),
            (new IntField('http_code', 'httpCode'))->addFlags(new Required()),
            (new IntField('priority', 'priority'))->addFlags(new Required()),
            (new IntField('query_params_handling', 'queryParamsHandling'))->addFlags(new Required()),
            (new BoolField('enabled', 'enabled')),

            (new FkField('sales_channel_id', 'salesChannelId', SalesChannelDefinition::class))
                ->addFlags(new ApiAware()),
            new ManyToOneAssociationField('salesChannel', 'sales_channel_id', SalesChannelDefinition::class, 'id', false),
        ]);
    }
}
```

---

#### [NEW FILE] `src/Entity/RegexRule/RegexRuleCollection.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RegexRule;

use Shopware\Core\Framework\DataAbstractionLayer\EntityCollection;

/**
 * @method void add(RegexRuleEntity $entity)
 * @method RegexRuleEntity|null first()
 * @method RegexRuleEntity|null last()
 */
class RegexRuleCollection extends EntityCollection
{
    protected function getExpectedClass(): string
    {
        return RegexRuleEntity::class;
    }
}
```

---

#### [MODIFY] `src/TopdataRedirectSW6.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Plugin;
use Shopware\Core\Framework\Plugin\Context\UninstallContext;

class TopdataRedirectSW6 extends Plugin
{
    public function uninstall(UninstallContext $uninstallContext): void
    {
        parent::uninstall($uninstallContext);

        if ($uninstallContext->keepUserData()) {
            return;
        }

        /** @var Connection $connection */
        $connection = $this->container->get(Connection::class);

        $connection->executeStatement('DROP TABLE IF EXISTS `tdr_successor_redirect`');
        $connection->executeStatement('DROP TABLE IF EXISTS `tdr_regex_rule`');
        $connection->executeStatement('DROP TABLE IF EXISTS `tdr_redirect`');
        $connection->executeStatement('DROP TABLE IF EXISTS `tdr_redirect_group`');
    }
}
```

---

#### [NEW FILE] `src/Migration/Migration1748764803CreateSuccessorRedirect.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Migration;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Migration\MigrationStep;

class Migration1748764803CreateSuccessorRedirect extends MigrationStep
{
    public function getCreationTimestamp(): int
    {
        return 1748764803;
    }

    public function update(Connection $connection): void
    {
        $sql = <<<SQL
        CREATE TABLE IF NOT EXISTS `tdr_successor_redirect` (
            `id` BINARY(16) NOT NULL,
            `name` VARCHAR(255) NOT NULL,
            `old_product_number` VARCHAR(255) NOT NULL COMMENT 'The old product number (e.g. ''1503'' or ''1503p'')',
            `new_product_id` BINARY(16) NOT NULL COMMENT 'FK to product — the successor product',
            `regex` VARCHAR(500) DEFAULT NULL COMMENT 'Optional regex to extract product number from URL. If null, source_url is matched literally.',
            `source_url` VARCHAR(1000) DEFAULT NULL COMMENT 'Optional exact URL match. If set, only this URL triggers the successor lookup.',
            `http_code` INT(3) NOT NULL DEFAULT 301,
            `priority` INT NOT NULL DEFAULT 0,
            `enabled` TINYINT(1) NOT NULL DEFAULT 1,
            `created_at` DATETIME(3) NOT NULL,
            `updated_at` DATETIME(3) DEFAULT NULL,
            PRIMARY KEY (`id`),
            KEY `idx_priority` (`priority`),
            KEY `idx_old_product` (`old_product_number`),
            CONSTRAINT `fk_successor_new_product` FOREIGN KEY (`new_product_id`)
                REFERENCES `product` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
SQL;
        $connection->executeStatement($sql);
    }

    public function updateDestructive(Connection $connection): void
    {
    }
}
```

---

#### [NEW FILE] `src/Entity/SuccessorRedirect/SuccessorRedirectEntity.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\SuccessorRedirect;

use Shopware\Core\Content\Product\ProductEntity;
use Shopware\Core\Framework\DataAbstractionLayer\Entity;
use Shopware\Core\Framework\DataAbstractionLayer\EntityIdTrait;

class SuccessorRedirectEntity extends Entity
{
    use EntityIdTrait;

    protected string $name;
    protected string $oldProductNumber;
    protected string $newProductId;
    protected ?string $regex = null;
    protected ?string $sourceUrl = null;
    protected int $httpCode = 301;
    protected int $priority = 0;
    protected bool $enabled = true;
    protected ?ProductEntity $newProduct = null;

    public function getName(): string { return $this->name; }
    public function setName(string $name): void { $this->name = $name; }

    public function getOldProductNumber(): string { return $this->oldProductNumber; }
    public function setOldProductNumber(string $oldProductNumber): void { $this->oldProductNumber = $oldProductNumber; }

    public function getNewProductId(): string { return $this->newProductId; }
    public function setNewProductId(string $newProductId): void { $this->newProductId = $newProductId; }

    public function getRegex(): ?string { return $this->regex; }
    public function setRegex(?string $regex): void { $this->regex = $regex; }

    public function getSourceUrl(): ?string { return $this->sourceUrl; }
    public function setSourceUrl(?string $sourceUrl): void { $this->sourceUrl = $sourceUrl; }

    public function getHttpCode(): int { return $this->httpCode; }
    public function setHttpCode(int $httpCode): void { $this->httpCode = $httpCode; }

    public function getPriority(): int { return $this->priority; }
    public function setPriority(int $priority): void { $this->priority = $priority; }

    public function isEnabled(): bool { return $this->enabled; }
    public function setEnabled(bool $enabled): void { $this->enabled = $enabled; }

    public function getNewProduct(): ?ProductEntity { return $this->newProduct; }
    public function setNewProduct(?ProductEntity $newProduct): void { $this->newProduct = $newProduct; }
}
```

---

#### [NEW FILE] `src/Entity/SuccessorRedirect/SuccessorRedirectDefinition.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\SuccessorRedirect;

use Shopware\Core\Content\Product\ProductDefinition;
use Shopware\Core\Framework\DataAbstractionLayer\EntityDefinition;
use Shopware\Core\Framework\DataAbstractionLayer\Field\BoolField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\FkField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\PrimaryKey;
use Shopware\Core\Framework\DataAbstractionLayer\Field\Flag\Required;
use Shopware\Core\Framework\DataAbstractionLayer\Field\IdField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\IntField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\ManyToOneAssociationField;
use Shopware\Core\Framework\DataAbstractionLayer\Field\StringField;
use Shopware\Core\Framework\DataAbstractionLayer\FieldCollection;

class SuccessorRedirectDefinition extends EntityDefinition
{
    public const ENTITY_NAME = 'tdr_successor_redirect';

    public function getEntityName(): string
    {
        return self::ENTITY_NAME;
    }

    public function getCollectionClass(): string
    {
        return SuccessorRedirectCollection::class;
    }

    public function getEntityClass(): string
    {
        return SuccessorRedirectEntity::class;
    }

    protected function defineFields(): FieldCollection
    {
        return new FieldCollection([
            (new IdField('id', 'id'))->addFlags(new PrimaryKey(), new Required()),

            (new StringField('name', 'name'))->addFlags(new Required()),
            (new StringField('old_product_number', 'oldProductNumber'))->addFlags(new Required()),
            (new FkField('new_product_id', 'newProductId', ProductDefinition::class))->addFlags(new Required()),
            new ManyToOneAssociationField('newProduct', 'new_product_id', ProductDefinition::class, 'id', false),
            new StringField('regex', 'regex'),
            new StringField('source_url', 'sourceUrl'),
            (new IntField('http_code', 'httpCode'))->addFlags(new Required()),
            (new IntField('priority', 'priority'))->addFlags(new Required()),
            new BoolField('enabled', 'enabled'),
        ]);
    }
}
```

---

#### [NEW FILE] `src/Entity/SuccessorRedirect/SuccessorRedirectCollection.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\SuccessorRedirect;

use Shopware\Core\Framework\DataAbstractionLayer\EntityCollection;

/**
 * @method void add(SuccessorRedirectEntity $entity)
 * @method SuccessorRedirectEntity|null first()
 * @method SuccessorRedirectEntity|null last()
 */
class SuccessorRedirectCollection extends EntityCollection
{
    protected function getExpectedClass(): string
    {
        return SuccessorRedirectEntity::class;
    }
}
```

---

### Phase 2.2: Core Redirect Engine

#### Files to create/modify:

| # | File | Purpose |
|---|------|---------|
| 15 | `src/Decorator/CanonicalRedirectServiceDecorator.php` | [NEW] The unified pipeline decorator |
| 16 | `src/Service/HitCounterService.php` | [NEW] Redis-backed rule hit counting service |
| 17 | `src/Command/HitStatsCommand.php` | [NEW] CLI command to view/reset hit stats |
| 18 | `src/Resources/config/services.xml` | [MODIFY] Register all services |
| 19 | `src/Resources/config/config.xml` | [MODIFY] Plugin configuration |

---

#### [NEW FILE] `src/Decorator/CanonicalRedirectServiceDecorator.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Decorator;

use Shopware\Core\Framework\Context;
use Shopware\Core\Framework\DataAbstractionLayer\EntityRepository;
use Shopware\Core\Framework\DataAbstractionLayer\Search\Criteria;
use Shopware\Core\Framework\DataAbstractionLayer\Search\Filter\EqualsFilter;
use Shopware\Core\Framework\DataAbstractionLayer\Search\Filter\OrFilter;
use Shopware\Core\Framework\DataAbstractionLayer\Search\Sorting\FieldSorting;
use Shopware\Core\Framework\Extensions\ExtensionDispatcher;
use Shopware\Core\Framework\Routing\CanonicalRedirectService;
use Shopware\Core\System\SystemConfig\SystemConfigService;
use Symfony\Component\HttpFoundation\RedirectResponse;
use Symfony\Component\HttpFoundation\Request;
use Topdata\TopdataRedirectSW6\Entity\RedirectGroup\RedirectGroupEntity;
use Topdata\TopdataRedirectSW6\Entity\RegexRule\RegexRuleEntity;
use Topdata\TopdataRedirectSW6\Entity\SuccessorRedirect\SuccessorRedirectEntity;
use Topdata\TopdataRedirectSW6\Service\HitCounterService;

class CanonicalRedirectServiceDecorator extends CanonicalRedirectService
{
    private readonly CanonicalRedirectService $inner;
    private readonly EntityRepository $groupRepository;
    private readonly EntityRepository $redirectRepository;
    private readonly EntityRepository $regexRuleRepository;
    private readonly EntityRepository $successorRepository;
    private readonly EntityRepository $seoUrlRepository;
    private readonly HitCounterService $hitCounter;

    public function __construct(
        CanonicalRedirectService $inner,
        SystemConfigService $configService,
        ExtensionDispatcher $extensionDispatcher,
        EntityRepository $groupRepository,
        EntityRepository $redirectRepository,
        EntityRepository $regexRuleRepository,
        EntityRepository $successorRepository,
        EntityRepository $seoUrlRepository,
        HitCounterService $hitCounter,
    ) {
        parent::__construct($configService, $extensionDispatcher);
        $this->inner = $inner;
        $this->groupRepository = $groupRepository;
        $this->redirectRepository = $redirectRepository;
        $this->regexRuleRepository = $regexRuleRepository;
        $this->successorRepository = $successorRepository;
        $this->seoUrlRepository = $seoUrlRepository;
        $this->hitCounter = $hitCounter;
    }

    public function getRedirect(Request $request): ?\Symfony\Component\HttpFoundation\Response
    {
        $requestUri = (string) $request->get('sw-original-request-uri');
        $requestBase = $request->getPathInfo();
        $salesChannelId = $request->get('sw-sales-channel-id');

        // Block overriding admin/api/widgets/store-api paths
        foreach (['/admin', '/api', '/widgets', '/store-api', '/_profiler'] as $prefix) {
            if (\strpos($requestBase, $prefix) === 0) {
                return $this->inner->getRedirect($request);
            }
        }

        $context = Context::createDefaultContext();
        $pipeline = $this->buildPipeline($salesChannelId, $context);

        foreach ($pipeline as $item) {
            if ($item instanceof RedirectGroupEntity) {
                $redirect = $this->matchInGroup($item, $requestUri);
                if ($redirect !== null) {
                    $targetUrl = $redirect->getTargetUrl() ?? '/';
                    $httpCode = $redirect->getHttpCode() ?? $item->getDefaultHttpCode();

                    $this->hitCounter->hit('group', $item->getId());
                    $this->hitCounter->hit('redirect', $redirect->getId());

                    $targetUrl = $this->normalizeTargetUrl($targetUrl);

                    return new RedirectResponse($targetUrl, $httpCode);
                }
            } elseif ($item instanceof RegexRuleEntity) {
                $targetUrl = $this->matchRegex($item, $requestUri);
                if ($targetUrl !== null) {
                    $this->hitCounter->hit('regex_rule', $item->getId());
                    $targetUrl = $this->normalizeTargetUrl($targetUrl);
                    return new RedirectResponse($targetUrl, $item->getHttpCode());
                }
            } elseif ($item instanceof SuccessorRedirectEntity) {
                $targetUrl = $this->matchSuccessor($item, $requestUri, $context);
                if ($targetUrl !== null) {
                    $this->hitCounter->hit('successor_redirect', $item->getId());
                    $targetUrl = $this->normalizeTargetUrl($targetUrl);
                    return new RedirectResponse($targetUrl, $item->getHttpCode());
                }
            }
        }

        return $this->inner->getRedirect($request);
    }

    /**
     * @return array<int, RedirectGroupEntity|RegexRuleEntity|SuccessorRedirectEntity>
     */
    private function buildPipeline(?string $salesChannelId, Context $context): array
    {
        $groups = $this->groupRepository->search(
            (new Criteria())
                ->addFilter(new EqualsFilter('enabled', true))
                ->addFilter(new OrFilter([
                    new EqualsFilter('salesChannelId', $salesChannelId),
                    new EqualsFilter('salesChannelId', null),
                ]))
                ->addSorting(new FieldSorting('priority', 'ASC'))
                ->addAssociations(['redirects']),
            $context
        )->getElements();

        $regexRules = $this->regexRuleRepository->search(
            (new Criteria())
                ->addFilter(new EqualsFilter('enabled', true))
                ->addFilter(new OrFilter([
                    new EqualsFilter('salesChannelId', $salesChannelId),
                    new EqualsFilter('salesChannelId', null),
                ]))
                ->addSorting(new FieldSorting('priority', 'ASC')),
            $context
        )->getElements();

        $successors = $this->successorRepository->search(
            (new Criteria())
                ->addFilter(new EqualsFilter('enabled', true))
                ->addSorting(new FieldSorting('priority', 'ASC'))
                ->addAssociations(['newProduct']),
            $context
        )->getElements();

        // Merge into unified pipeline sorted by priority
        $pipeline = array_merge($groups, $regexRules, $successors);

        \usort($pipeline, function (RedirectGroupEntity|RegexRuleEntity|SuccessorRedirectEntity $a, RedirectGroupEntity|RegexRuleEntity|SuccessorRedirectEntity $b): int {
            return $a->getPriority() <=> $b->getPriority();
        });

        return $pipeline;
    }

    private function matchSuccessor(SuccessorRedirectEntity $rule, string $requestUri, Context $context): ?string
    {
        $productNumber = null;

        // Strategy 1: Try exact URL match
        if ($rule->getSourceUrl() !== null) {
            $srcUrl = $rule->getSourceUrl();
            if ($srcUrl === $requestUri || $srcUrl === '/' . \ltrim($requestUri, '/')) {
                $productNumber = $rule->getOldProductNumber();
            }
        }

        // Strategy 2: Try regex extraction
        if ($productNumber === null && $rule->getRegex() !== null) {
            $delimiter = '@';
            $regex = $rule->getRegex();
            if (!\str_starts_with($regex, $delimiter)) {
                $regex = $delimiter . $regex . $delimiter;
            }
            try {
                if (\preg_match($regex, $requestUri, $matches)) {
                    $productNumber = \preg_replace($regex, $rule->getOldProductNumber(), $requestUri);
                    // oldProductNumber may contain $1 references
                    if ($productNumber === null) {
                        return null;
                    }
                }
            } catch (\Throwable) {
                return null;
            }
        }

        // Strategy 3: Check if the request URI literally contains the old product number
        if ($productNumber === null) {
            $oldNum = $rule->getOldProductNumber();
            if (\str_contains($requestUri, $oldNum)) {
                $productNumber = $oldNum;
            }
        }

        if ($productNumber === null) {
            return null;
        }

        // Resolve the new product's canonical SEO URL
        $newProductId = $rule->getNewProductId();

        $criteria = new Criteria();
        $criteria->addFilter(new EqualsFilter('routeName', 'frontend.detail.page'));
        $criteria->addFilter(new EqualsFilter('foreignKey', $newProductId));
        $criteria->addFilter(new EqualsFilter('isCanonical', true));
        $criteria->addFilter(new EqualsFilter('isDeleted', false));
        $criteria->setLimit(1);

        $seoUrl = $this->seoUrlRepository->search($criteria, $context)->first();

        if ($seoUrl === null) {
            // Fallback: redirect to the product detail page directly (SW6 will resolve)
            return '/detail/' . $newProductId;
        }

        $path = $seoUrl->getSeoPathInfo();
        if ($path === null || $path === '') {
            return '/detail/' . $newProductId;
        }

        return '/' . \ltrim($path, '/');
    }

    private function matchInGroup(RedirectGroupEntity $group, string $requestUri): ?\Topdata\TopdataRedirectSW6\Entity\Redirect\RedirectEntity
    {
        $redirects = $group->getRedirects();
        if ($redirects === null) {
            return null;
        }

        foreach ($redirects as $redirect) {
            if (!$redirect->isEnabled()) {
                continue;
            }

            $sourceUrl = $redirect->getSourceUrl();
            if ($sourceUrl === $requestUri || $sourceUrl === '/' . \ltrim($requestUri, '/')) {
                return $redirect;
            }
        }

        return null;
    }

    private function matchRegex(RegexRuleEntity $rule, string $requestUri): ?string
    {
        $regex = $rule->getRegex();

        // Auto-add delimiters if not present
        $delimiter = '@';
        if (!\str_starts_with($regex, $delimiter)) {
            $regex = $delimiter . $regex . $delimiter;
        }

        try {
            if (!\preg_match($regex, $requestUri)) {
                return null;
            }
        } catch (\Throwable) {
            return null;
        }

        $targetUrl = \preg_replace($regex, $rule->getReplacement(), $requestUri);

        if ($targetUrl === null || $targetUrl === '' || $targetUrl === $requestUri) {
            return null;
        }

        return $targetUrl;
    }

    private function normalizeTargetUrl(string $targetUrl): string
    {
        if (\str_starts_with($targetUrl, 'http:') || \str_starts_with($targetUrl, 'https:')) {
            return $targetUrl;
        }

        if (\str_starts_with($targetUrl, 'www.')) {
            return 'http://' . $targetUrl;
        }

        if (!\str_starts_with($targetUrl, '/')) {
            return '/' . $targetUrl;
        }

        return $targetUrl;
    }
}
```

---

### Phase 2.2b: Redis Rule-Hit Counting

An optional Redis-backed hit counter that records how many times each redirect rule is matched. Useful for analytics, identifying dead rules, and measuring redirect traffic.

**Key design decisions:**
- Counts are stored in Redis (fast, no DB writes on the hot path) using `INCR` on keys: `tdr:hit:{entityType}:{entityId}`
- Entity types: `group`, `redirect`, `regex_rule`, `successor_redirect`
- Counts are never deleted on rule update/delete — they accumulate. A CLI command provides reset functionality.
- The feature is opt-in via `config.xml` (`enableRedisHitCounting`). When disabled, the `HitCounterService` becomes a no-op.
- Shopware bundles a Redis connection natively. The plugin expects a configured `redis` connection — if unavailable, the counter degrades gracefully (logs a warning, no-ops).

**Integration into the pipeline:** The `CanonicalRedirectServiceDecorator` calls `$this->hitCounter->hit(...)` for each entity type after a successful match. The hit counter is the **last action** before returning the `RedirectResponse` — it must never delay or break the redirect.

---

#### [NEW FILE] `src/Service/HitCounterService.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Service;

use Psr\Log\LoggerInterface;
use Shopware\Core\Framework\Adapter\Cache\Redis\RedisConnection;

class HitCounterService
{
    private const KEY_PREFIX = 'tdr:hit';

    private readonly ?\Redis $redis;

    public function __construct(
        ?RedisConnection $redisConnection,
        private readonly LoggerInterface $logger,
        private readonly bool $enabled,
    ) {
        $this->redis = $redisConnection?->getRedis();
    }

    public function hit(string $entityType, string $entityId): void
    {
        if (!$this->enabled || $this->redis === null) {
            return;
        }

        try {
            $key = \sprintf('%s:%s:%s', self::KEY_PREFIX, $entityType, $entityId);
            $this->redis->incr($key);
        } catch (\Throwable $e) {
            $this->logger->warning('HitCounterService: Redis INCR failed', [
                'exception' => $e->getMessage(),
                'entityType' => $entityType,
                'entityId' => $entityId,
            ]);
        }
    }

    public function get(string $entityType, string $entityId): int
    {
        if ($this->redis === null) {
            return 0;
        }

        try {
            $key = \sprintf('%s:%s:%s', self::KEY_PREFIX, $entityType, $entityId);
            $val = $this->redis->get($key);

            return $val !== false ? (int) $val : 0;
        } catch (\Throwable) {
            return 0;
        }
    }

    /**
     * @return array<string, int> keyed by entity ID
     */
    public function getAll(string $entityType): array
    {
        if ($this->redis === null) {
            return [];
        }

        try {
            $pattern = \sprintf('%s:%s:*', self::KEY_PREFIX, $entityType);
            $keys = $this->redis->keys($pattern);
            if ($keys === false || \count($keys) === 0) {
                return [];
            }

            $result = [];
            $prefixLen = \strlen(self::KEY_PREFIX) + 1 + \strlen($entityType) + 1;

            $values = $this->redis->mget($keys);
            if ($values === false) {
                return [];
            }

            foreach ($keys as $i => $key) {
                $entityId = \substr($key, $prefixLen);
                $result[$entityId] = isset($values[$i]) ? (int) $values[$i] : 0;
            }

            return $result;
        } catch (\Throwable) {
            return [];
        }
    }

    public function reset(string $entityType, string $entityId): void
    {
        if ($this->redis === null) {
            return;
        }

        try {
            $key = \sprintf('%s:%s:%s', self::KEY_PREFIX, $entityType, $entityId);
            $this->redis->del($key);
        } catch (\Throwable) {
        }
    }

    public function resetAll(?string $entityType = null): void
    {
        if ($this->redis === null) {
            return;
        }

        try {
            $pattern = $entityType !== null
                ? \sprintf('%s:%s:*', self::KEY_PREFIX, $entityType)
                : \sprintf('%s:*', self::KEY_PREFIX);

            $keys = $this->redis->keys($pattern);
            if ($keys !== false && \count($keys) > 0) {
                $this->redis->del($keys);
            }
        } catch (\Throwable) {
        }
    }

    public function isAvailable(): bool
    {
        return $this->enabled && $this->redis !== null;
    }
}
```

---

#### [NEW FILE] `src/Command/HitStatsCommand.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Command;

use Shopware\Core\Framework\Context;
use Shopware\Core\Framework\DataAbstractionLayer\EntityRepository;
use Shopware\Core\Framework\DataAbstractionLayer\Search\Criteria;
use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Input\InputOption;
use Symfony\Component\Console\Output\OutputInterface;
use Topdata\TopdataFoundationSW6\Util\CliLogger;
use Topdata\TopdataRedirectSW6\Service\HitCounterService;

#[AsCommand(
    name: 'topdata:redirect:hit-stats',
    description: 'Show or reset Redis hit counters for redirect rules'
)]
class HitStatsCommand extends Command
{
    public function __construct(
        private readonly HitCounterService $hitCounter,
        private readonly EntityRepository $groupRepository,
        private readonly EntityRepository $redirectRepository,
        private readonly EntityRepository $regexRuleRepository,
        private readonly EntityRepository $successorRepository,
    ) {
        parent::__construct();
    }

    protected function configure(): void
    {
        $this->addOption('reset', null, InputOption::VALUE_NONE, 'Reset all hit counters');
        $this->addOption('type', null, InputOption::VALUE_REQUIRED, 'Filter by type: group, redirect, regex_rule, successor_redirect');
        $this->addOption('min', null, InputOption::VALUE_REQUIRED, 'Minimum hits to display', '0');
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        CliLogger::setCliStyle($input, $output);
        CliLogger::title('Redirect Rule Hit Statistics');

        if (!$this->hitCounter->isAvailable()) {
            CliLogger::warning('Redis hit counting is disabled or unavailable.');
            return Command::FAILURE;
        }

        if ($input->getOption('reset')) {
            $type = $input->getOption('type');
            $this->hitCounter->resetAll($type);
            $label = $type ? "all '{$type}' counters" : 'all counters';
            CliLogger::success("Reset {$label}.");
            return Command::SUCCESS;
        }

        $minHits = (int) $input->getOption('min');
        $typeFilter = $input->getOption('type');
        $context = Context::createDefaultContext();

        $sections = [];

        if ($typeFilter === null || $typeFilter === 'group') {
            $sections[] = $this->buildGroupSection($context, $minHits);
        }
        if ($typeFilter === null || $typeFilter === 'regex_rule') {
            $sections[] = $this->buildRegexSection($context, $minHits);
        }
        if ($typeFilter === null || $typeFilter === 'successor_redirect') {
            $sections[] = $this->buildSuccessorSection($context, $minHits);
        }

        $sections = \array_filter($sections);

        if (\count($sections) === 0) {
            CliLogger::info('No rules with hits found.');
        } else {
            foreach ($sections as $section) {
                CliLogger::writeln($section);
            }
        }

        return Command::SUCCESS;
    }

    private function buildGroupSection(Context $context, int $minHits): ?string
    {
        $groups = $this->groupRepository->search(new Criteria(), $context)->getElements();
        $type = 'group';
        $lines = [];

        foreach ($groups as $group) {
            $hits = $this->hitCounter->get($type, $group->getId());
            if ($hits >= $minHits) {
                $lines[] = \sprintf('  [GROUP] %s (ID: %s) — %d hits', $group->getName(), $group->getId(), $hits);
            }
        }

        if (\count($lines) === 0) {
            return null;
        }

        return "--- Redirect Groups ---\n" . \implode("\n", $lines);
    }

    private function buildRegexSection(Context $context, int $minHits): ?string
    {
        $rules = $this->regexRuleRepository->search(new Criteria(), $context)->getElements();
        $type = 'regex_rule';
        $lines = [];

        foreach ($rules as $rule) {
            $hits = $this->hitCounter->get($type, $rule->getId());
            if ($hits >= $minHits) {
                $lines[] = \sprintf('  [REGEX] %s (ID: %s) — %d hits', $rule->getName(), $rule->getId(), $hits);
            }
        }

        if (\count($lines) === 0) {
            return null;
        }

        return "--- Regex Rules ---\n" . \implode("\n", $lines);
    }

    private function buildSuccessorSection(Context $context, int $minHits): ?string
    {
        $successors = $this->successorRepository->search(new Criteria(), $context)->getElements();
        $type = 'successor_redirect';
        $lines = [];

        foreach ($successors as $successor) {
            $hits = $this->hitCounter->get($type, $successor->getId());
            if ($hits >= $minHits) {
                $lines[] = \sprintf('  [SUCCESSOR] %s (ID: %s) — %d hits', $successor->getName(), $successor->getId(), $hits);
            }
        }

        if (\count($lines) === 0) {
            return null;
        }

        return "--- Successor Redirects ---\n" . \implode("\n", $lines);
    }
}
```

---

#### [MODIFY] `src/Resources/config/services.xml`

Replace the entire file:

```xml
<?xml version="1.0" ?>
<container xmlns="http://symfony.com/schema/dic/services"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xsi:schemaLocation="http://symfony.com/schema/dic/services http://symfony.com/schema/dic/services/services-1.0.xsd">

    <services>
        <!-- Entity Definitions -->
        <service id="Topdata\TopdataRedirectSW6\Entity\RedirectGroup\RedirectGroupDefinition">
            <tag name="shopware.entity.definition" entity="tdr_redirect_group"/>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Entity\Redirect\RedirectDefinition">
            <tag name="shopware.entity.definition" entity="tdr_redirect"/>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Entity\RegexRule\RegexRuleDefinition">
            <tag name="shopware.entity.definition" entity="tdr_regex_rule"/>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Entity\SuccessorRedirect\SuccessorRedirectDefinition">
            <tag name="shopware.entity.definition" entity="tdr_successor_redirect"/>
        </service>

        <!-- Redis Hit Counting -->
        <service id="Topdata\TopdataRedirectSW6\Service\HitCounterService">
            <argument type="service" id="Shopware\Core\Framework\Adapter\Cache\Redis\RedisConnection" on-invalid="null"/>
            <argument type="service" id="logger"/>
            <argument>%TopdataRedirectSW6.config.enableRedisHitCounting%</argument>
        </service>

        <!-- Core Decorator -->
        <service id="Topdata\TopdataRedirectSW6\Decorator\CanonicalRedirectServiceDecorator"
                 decorates="Shopware\Core\Framework\Routing\CanonicalRedirectService">

            <argument type="service" id="Topdata\TopdataRedirectSW6\Decorator\CanonicalRedirectServiceDecorator.inner"/>
            <argument type="service" id="Shopware\Core\System\SystemConfig\SystemConfigService"/>
            <argument type="service" id="Shopware\Core\Framework\Extensions\ExtensionDispatcher"/>
            <argument type="service" id="tdr_redirect_group.repository"/>
            <argument type="service" id="tdr_redirect.repository"/>
            <argument type="service" id="tdr_regex_rule.repository"/>
            <argument type="service" id="tdr_successor_redirect.repository"/>
            <argument type="service" id="seo_url.repository"/>
            <argument type="service" id="Topdata\TopdataRedirectSW6\Service\HitCounterService"/>
        </service>

        <!-- CLI Commands -->
        <service id="Topdata\TopdataRedirectSW6\Command\ImportRedirectCommand">
            <argument type="service" id="tdr_redirect_group.repository"/>
            <argument type="service" id="tdr_redirect.repository"/>
            <argument type="service" id="Doctrine\DBAL\Connection"/>
            <tag name="console.command"/>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Command\ListRulesCommand">
            <argument type="service" id="tdr_redirect_group.repository"/>
            <argument type="service" id="tdr_regex_rule.repository"/>
            <tag name="console.command"/>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Command\HitStatsCommand">
            <argument type="service" id="Topdata\TopdataRedirectSW6\Service\HitCounterService"/>
            <argument type="service" id="tdr_redirect_group.repository"/>
            <argument type="service" id="tdr_redirect.repository"/>
            <argument type="service" id="tdr_regex_rule.repository"/>
            <argument type="service" id="tdr_successor_redirect.repository"/>
            <tag name="console.command"/>
        </service>

        <!-- Clean up skeleton services -->
        <service id="Topdata\TopdataRedirectSW6\Controller\StorefrontExampleController" public="true">
            <call method="setContainer">
                <argument type="service" id="service_container"/>
            </call>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Controller\AdminApiExampleController" public="true">
            <call method="setContainer">
                <argument type="service" id="service_container"/>
            </call>
        </service>
    </services>
</container>
```

---

#### [MODIFY] `src/Resources/config/config.xml`

Replace with meaningful configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/shopware/platform/trunk/src/Core/System/SystemConfig/Schema/config.xsd">
    <card>
        <title>Redirect Engine</title>
        <title lang="de-DE">Redirect-Engine</title>

        <input-field type="bool">
            <name>lowercaseUrlRedirect</name>
            <label>Redirect uppercase URLs to lowercase</label>
            <label lang="de-DE">Grossbuchstaben-URLs auf Kleinbuchstaben umleiten</label>
            <description>When enabled, URLs with uppercase letters are redirected to their lowercase version (301) if a matching SEO URL exists.</description>
            <description lang="de-DE">Wenn aktiviert, werden URLs mit Grossbuchstaben automatisch auf die Kleinbuchstaben-Version weitergeleitet (301), falls eine passende SEO-URL existiert.</description>
            <defaultValue>true</defaultValue>
        </input-field>
    </card>

    <card>
        <title>Redis Hit Counting</title>
        <title lang="de-DE">Redis-Trefferzählung</title>

        <input-field type="bool">
            <name>enableRedisHitCounting</name>
            <label>Enable Redis hit counting for redirect rules</label>
            <label lang="de-DE">Redis-Trefferzählung für Weiterleitungsregeln aktivieren</label>
            <description>When enabled, each matched rule increments a Redis counter (requires a configured Redis connection). View stats via 'bin/console topdata:redirect:hit-stats'.</description>
            <description lang="de-DE">Wenn aktiviert, wird bei jeder getroffenen Regel ein Redis-Zähler erhöht (erfordert eine konfigurierte Redis-Verbindung). Statistiken anzeigen mit 'bin/console topdata:redirect:hit-stats'.</description>
            <defaultValue>false</defaultValue>
        </input-field>
    </card>
</config>
```

---

### Phase 2.3: Admin UI (Vue.js)

This phase requires significant frontend work. The admin module structure mirrors the entity hierarchy.

**Directory structure:**
```
src/Resources/app/administration/src/
├── main.js
├── module/
│   └── topdata-redirect-sw6/
│       ├── index.js
│       ├── snippet/
│       │   ├── de-DE.json
│       │   └── en-GB.json
│               ├── page/
│       │   ├── topdata-redirect-overview/
│       │   │   ├── index.js
│       │   │   └── index.html.twig
│       │   ├── topdata-redirect-group-detail/
│       │   │   ├── index.js
│       │   │   └── index.html.twig
│       │   ├── topdata-redirect-regex-detail/
│       │   │   ├── index.js
│       │   │   └── index.html.twig
│       │   └── topdata-redirect-successor-detail/
│       │       ├── index.js
│       │       └── index.html.twig
│       └── component/
│           ├── topdata-redirect-grid/
│           │   ├── index.js
│           │   └── index.html.twig
│           └── topdata-redirect-group-priority/
│               ├── index.js
│               └── index.html.twig
```

**Key features of each page:**

**Overview page:**
- Three sections: "Redirect Groups", "Regex Rules", "Successor Redirects"
- Each shows a sortable grid with priority column
- Drag-and-drop to reorder priority (inline edit)
- Add/delete actions
- **Hit count column** (if Redis hit counting is enabled): shows the number of hits per rule, fetched via the HitCounterService API

**Group detail page:**
- Group metadata (name, priority, default HTTP code, query params handling, sales channel)
- Nested grid of Redirect entries within the group
- "Add Redirect" button → inline form
- Import redirects from the old `ScopPlatformRedirecter` plugin's table

**Regex detail page:**
- Name, regex pattern, replacement, HTTP code, priority, query params handling, sales channel
- Test button to try the regex against a sample URL

**Component: Priority grid:**
- Reusable sortable grid with drag-and-drop
- Columns: priority, name/url, http code, enabled, actions
- AJAX save on reorder

The admin module requires a Vite build. After creating the files, run:
```bash
composer build:js:admin
```

---

### Phase 2.4: CLI Commands

#### [MODIFY] `src/Command/ExampleCommand.php` → repurpose or delete

Create two meaningful commands:

#### [NEW FILE] `src/Command/ImportRedirectCommand.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Command;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Context;
use Shopware\Core\Framework\DataAbstractionLayer\EntityRepository;
use Shopware\Core\Framework\Uuid\Uuid;
use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Input\InputOption;
use Symfony\Component\Console\Output\OutputInterface;
use Topdata\TopdataFoundationSW6\Util\CliLogger;

#[AsCommand(
    name: 'topdata:redirect:import',
    description: 'Import redirects from ScopPlatformRedirecter plugin'
)]
class ImportRedirectCommand extends Command
{
    public function __construct(
        private readonly EntityRepository $groupRepository,
        private readonly EntityRepository $redirectRepository,
        private readonly Connection $connection,
    ) {
        parent::__construct();
    }

    protected function configure(): void
    {
        $this->addOption('dry-run', null, InputOption::VALUE_NONE, 'Only count, do not import');
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        CliLogger::setCliStyle($input, $output);
        CliLogger::title('Import redirects from ScopPlatformRedirecter');

        // Check if old table exists
        $schema = $this->connection->createSchemaManager();
        if (!$schema->tablesExist(['scop_platform_redirecter_redirect'])) {
            CliLogger::warning('Table scop_platform_redirecter_redirect does not exist. Nothing to import.');
            return Command::SUCCESS;
        }

        $count = (int) $this->connection->fetchOne(
            'SELECT COUNT(*) FROM scop_platform_redirecter_redirect WHERE enabled = 1'
        );

        if ($count === 0) {
            CliLogger::info('No enabled redirects found in old plugin.');
            return Command::SUCCESS;
        }

        CliLogger::info("Found {$count} enabled redirects to import.");

        if ($input->getOption('dry-run')) {
            return Command::SUCCESS;
        }

        // Create a default group for imported redirects
        $groupId = Uuid::randomHex();
        $this->groupRepository->create([[
            'id' => $groupId,
            'name' => 'Imported from ScopPlatformRedirecter',
            'priority' => 0,
            'defaultHttpCode' => 301,
            'queryParamsHandling' => 0,
            'enabled' => true,
        ]], Context::createDefaultContext());

        // Batch fetch and insert
        $rows = $this->connection->fetchAllAssociative(
            'SELECT sourceURL, targetURL, httpCode, queryParamsHandling, salesChannelId, enabled
             FROM scop_platform_redirecter_redirect WHERE enabled = 1'
        );

        $batchSize = 100;
        $batches = array_chunk($rows, $batchSize);
        $imported = 0;

        foreach ($batches as $batch) {
            $items = [];
            foreach ($batch as $row) {
                $items[] = [
                    'id' => Uuid::randomHex(),
                    'groupId' => $groupId,
                    'sourceUrl' => $row['sourceURL'],
                    'targetUrl' => $row['targetURL'],
                    'httpCode' => $row['httpCode'] ? (int) $row['httpCode'] : null,
                    'enabled' => (bool) $row['enabled'],
                ];
            }
            $this->redirectRepository->create($items, Context::createDefaultContext());
            $imported += count($items);
            CliLogger::progress($imported, $count, 'Importing redirects');
        }

        CliLogger::success("Imported {$imported} redirects into group 'Imported from ScopPlatformRedirecter'.");
        return Command::SUCCESS;
    }
}
```

---

#### [NEW FILE] `src/Command/ListRulesCommand.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Command;

use Shopware\Core\Framework\Context;
use Shopware\Core\Framework\DataAbstractionLayer\EntityRepository;
use Shopware\Core\Framework\DataAbstractionLayer\Search\Criteria;
use Shopware\Core\Framework\DataAbstractionLayer\Search\Filter\EqualsFilter;
use Shopware\Core\Framework\DataAbstractionLayer\Search\Sorting\FieldSorting;
use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;
use Topdata\TopdataFoundationSW6\Util\CliLogger;

#[AsCommand(
    name: 'topdata:redirect:list',
    description: 'List all redirect groups and regex rules in pipeline order'
)]
class ListRulesCommand extends Command
{
    public function __construct(
        private readonly EntityRepository $groupRepository,
        private readonly EntityRepository $regexRuleRepository,
    ) {
        parent::__construct();
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        CliLogger::setCliStyle($input, $output);
        CliLogger::title('Redirect Pipeline');

        $context = Context::createDefaultContext();

        // Fetch groups
        $groups = $this->groupRepository->search(
            (new Criteria())
                ->addFilter(new EqualsFilter('enabled', true))
                ->addSorting(new FieldSorting('priority', 'ASC'))
                ->addAssociations(['redirects']),
            $context
        );

        // Fetch regex rules
        $regexRules = $this->regexRuleRepository->search(
            (new Criteria())
                ->addFilter(new EqualsFilter('enabled', true))
                ->addSorting(new FieldSorting('priority', 'ASC')),
            $context
        );

        // Build combined pipeline
        $pipeline = [];
        foreach ($groups as $group) {
            $pipeline[] = ['type' => 'GROUP', 'priority' => $group->getPriority(), 'name' => $group->getName(), 'count' => $group->getRedirects()?->count() ?? 0];
        }
        foreach ($regexRules as $rule) {
            $pipeline[] = ['type' => 'REGEX', 'priority' => $rule->getPriority(), 'name' => $rule->getName(), 'pattern' => $rule->getRegex()];
        }

        \usort($pipeline, fn(array $a, array $b) => $a['priority'] <=> $b['priority']);

        if (empty($pipeline)) {
            CliLogger::info('No enabled rules in the pipeline.');
            return Command::SUCCESS;
        }

        foreach ($pipeline as $item) {
            $label = \sprintf('[%s] prio=%d  %s', $item['type'], $item['priority'], $item['name']);
            if ($item['type'] === 'GROUP') {
                $label .= \sprintf(' (%d redirects)', $item['count']);
            } else {
                $label .= \sprintf('  → %s', $item['pattern']);
            }
            CliLogger::writeln($label);
        }

        return Command::SUCCESS;
    }
}
```

Also delete or repurpose:
- [DELETE] `src/Command/ExampleCommand.php`
- [DELETE] `src/Controller/StorefrontExampleController.php`
- [DELETE] `src/Controller/AdminApiExampleController.php`
- [DELETE] `src/Resources/views/storefront/example.html.twig`

---

### Phase 2.5: Testing & Documentation

#### Test structure (PHPUnit):

Create `tests/TestBootstrap.php` and `tests/Decorator/CanonicalRedirectServiceDecoratorTest.php` with:

1. **Pipeline ordering test**: Verify that groups and regex rules are merged and sorted correctly
2. **Exact match test**: RedirectGroup with a Redirect entry matches the correct URL
3. **Regex match test**: RegexRule matches and replaces correctly
4. **Sales channel filter test**: Rules are only applied to matching sales channels
5. **Fallback test**: When no rule matches, the inner service is called
6. **Invalid regex test**: Bad regex patterns are silently skipped

Also create `tests/Service/HitCounterServiceTest.php` with:

7. **Hit increment test**: Calling `hit()` increments Redis counter by 1
8. **Get/GetAll test**: Retrieve counters for specific entities or types
9. **Reset test**: Reset single or all counters
10. **Graceful degradation test**: Counter no-ops when Redis is unavailable or feature is disabled

#### [MODIFY] `README.md`

Replace with comprehensive documentation covering:
- Plugin purpose and architecture
- Installation and configuration
- Managing Redirect Groups
- Managing Regex Rules
- Pipeline ordering (drag-and-drop)
- Redis hit counting (enabling, viewing stats via CLI)
- CLI commands reference
- Importing from ScopPlatformRedirecter
- Migration guide from old plugin

---

## Pipeline Priority Examples

### Example 1: iShop legacy URLs + manual redirects + successor products

| Priority | Type | Name | Details |
|----------|------|------|---------|
| 0 | RedirectGroup | Manual redirects | Exact URLs: `/old-page` → `/new-page` |
| 10 | RegexRule | iShop legacy product URLs | Pattern: `^/p/[^/]+/(\d+)p/?$` → `/detail/$1` |
| 15 | SuccessorRedirect | Discontinued products | `1503` → `2500` (resolves SEO URL for product 2500) |
| 20 | RedirectGroup | Auto-deleted products | Auto-generated redirects |

Processing order: manual exact matches → regex iShop fallback → successor product redirects → auto-deleted product redirects.

### Example 2: Regex before exact matches (override)

| Priority | Type | Name | Details |
|----------|------|------|---------|
| 0 | RegexRule | Catch-all legacy pattern | Pattern: `^/old/(.+)$` → `/new/$1` |
| 10 | RedirectGroup | Manual overrides | Specific exceptions to the catch-all |

Processing order: catch-all regex first, then specific manual overrides.

### Example 3: Successor product redirect with regex extraction

| Priority | Type | Name | Details |
|----------|------|------|---------|
| 0 | SuccessorRedirect | iShop successor products | Regex: `^/p/[^/]+/(\d+)p/?$`, old: `$1`, new product: `2500` |

A request to `/p/old-name/1503p/` matches the successor rule. The regex extracts `1503`, and because the `oldProductNumber` is a replacement pattern (`$1`), it resolves to `1503`. This is looked up conceptually — but since the rule points directly to product `2500` (the successor), it always redirects to the successor regardless of which old number was extracted. The regex just serves as the URL trigger pattern; the `oldProductNumber` field can contain `$1` references or a literal number. In this case, `oldProductNumber = $1` means "match any product number" and `newProductId` (in the DB) is the fixed successor product.

---

## Future Extensibility

The architecture supports adding new "peer" types alongside `RedirectGroup`, `RegexRule`, and `SuccessorRedirect`. For example:

**CategoryRedirect**: A peer that maps old category URLs to new categories, resolving the canonical navigation SEO URL.

**CustomControllerRedirect**: A peer that matches specific URL patterns and forwards to a custom controller instead of a simple redirect.

Adding a new peer type means:
1. Create migration + entity + definition
2. Register in `services.xml`
3. Add a match method to `CanonicalRedirectServiceDecorator` + add to pipeline
4. Add admin UI module

No existing data or logic needs to change — the new type is just another item in the `usort`-ed pipeline.

---

## Verification

After implementation, verify with:

1. **Install plugin**: `bin/console plugin:install --activate TopdataRedirectSW6` + run migrations
2. **Create a group**: via admin UI or DAL
3. **Add redirects**: within the group, e.g., `/old-product` → `/new-product`
4. **Create a regex rule**: e.g., `^/p/[^/]+/(\d+)p/?$` → `/detail/$1`
5. **Create a successor redirect**: point old product number `1503` to new product ID of `2500`, with regex `^/p/[^/]+/(\d+)p/?$` and `oldProductNumber = $1`
6. **Test URLs**:
   - `/old-product` → 301 → `/new-product`
   - `/p/any-name/1503p/` → 301 → `/detail/1503` (regex rule matches first at lower priority)
   - `/p/legacy-name/2500p/` → 301 → `/correct-seo-url-for-product-2500` (successor resolves)
   - `/unknown-page` → no redirect (falls through)
7. **CLI**: `bin/console topdata:redirect:list`
8. **Import**: `bin/console topdata:redirect:import`
9. **Admin UI**: Verify drag-and-drop reordering, CRUD operations
10. **Redis hit counting**:
    - Enable `enableRedisHitCounting` in plugin config and configure a Redis connection in Shopware
    - Hit a few redirect URLs, then run `bin/console topdata:redirect:hit-stats`
    - Verify counters are incremented correctly
    - Test `--reset` and `--type` filters
    - Disable the config option and verify the feature degrades gracefully (no errors, no-ops)
11. **PHPStan**: `composer phpstan` (should pass at level max)
12. **Tests**: `composer test:unit`
