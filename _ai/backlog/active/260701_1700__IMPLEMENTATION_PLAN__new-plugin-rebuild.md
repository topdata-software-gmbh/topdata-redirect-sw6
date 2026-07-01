---
filename: "_ai/backlog/active/260701_1700__IMPLEMENTATION_PLAN__new-plugin-rebuild.md"
title: "Phase 2: New Topdata Redirect SW6 Plugin — Complete Rebuild"
createdAt: 2026-07-01 17:00
updatedAt: 2026-07-02 01:09
status: draft
priority: critical
tags: [rebuild, redirect, groups, regex, import, admin-ui, redis, hit-counting]
estimatedComplexity: complex
documentType: IMPLEMENTATION_PLAN
---

# Topdata Redirect SW6 Plugin

## Problem

The legacy `ScopPlatformRedirecter` plugin (scope01 GmbH) has several architectural limitations:

1. **Flat redirect list** — all redirects are at the same level with no grouping or ordering concept.
2. **No priority pipeline** — exact-match redirects and regex fallback cannot be interleaved.
3. **No extensibility** — adding new redirect types (e.g., successor products) requires schema changes.
4. **Cumbersome import/export** — relies on Shopware's generic import/export profiles.
5. **No drag-and-drop ordering** in the admin UI.


## Solution

A new Shopware 6.7 plugin (`TopdataRedirectSW6`) with a clean, domain-driven "Matcher" pipeline consisting of three primary peer entities:

```
RedirectMatcherPathMap (priority=N)   RedirectMatcherRegex (priority=N)   RedirectMatcherProductSuccessor (priority=N)
    └── PathMapEntry (exact)               (standalone regex pattern)         (old product -> new product lookup)
```

- **RedirectMatcherPathMap**: A priority-ordered container for literal mapping rules.
- **RedirectMatcherPathMapEntry**: An individual exact `sourcePath` $\rightarrow$ `targetPath` mapping row belonging to a Path Map.
- **RedirectMatcherRegex**: A standalone regex-based redirect rule — peer of `RedirectMatcherPathMap` at the same priority level.
- **RedirectMatcherProductSuccessor**: Maps an old product number to a new product. When matched, dynamically resolves the successor product's SEO URL and redirects there.

The **unified pipeline** merges the Path Maps, Regex rules, and Product Successors, sorts them all by priority, and evaluates them sequentially until the first match is found.

The plugin decorates `Shopware\Core\Framework\Routing\CanonicalRedirectService` (the same integration point as the old plugin) and includes:
- Full admin UI (Vue.js) with drag-and-drop reordering.
- CLI commands for import/export and management.
- A migration path from the old `ScopPlatformRedirecter` plugin.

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
│    2. Fetch all enabled RedirectMatcherPathMaps             │
│    3. Fetch all enabled RedirectMatcherRegexes               │
│    4. Fetch all enabled RedirectMatcherProductSuccessors     │
│    5. Merge by priority ASC                                  │
│    6. Iterate pipeline:                                      │
│       - PathMap   → check each Entry (exact path match)     │
│       - Regex     → preg_match + preg_replace               │
│       - Successor → extract product number → resolve SEO    │
│    7. First match → RedirectResponse                         │
│    8. No match → parent::getRedirect() (SW6 default)        │
└─────────────────────────────────────────────────────────────┘

Tables:
  tdr_redirect_matcher_path_map  ← 1:N →  tdr_redirect_matcher_path_map_entry
  tdr_redirect_matcher_regex              (standalone, same level as map)
  tdr_redirect_matcher_product_successor  (standalone, same level as map)
```

---

## Phase Breakdown

### Phase 2.1: Foundation & Data Layer

#### Files to create:

| # | File | Purpose |
|---|------|---------|
| 1 | `src/Migration/Migration1748764800CreateRedirectMatcherPathMap.php` | Create `tdr_redirect_matcher_path_map` table |
| 2 | `src/Migration/Migration1748764801CreateRedirectMatcherPathMapEntry.php` | Create `tdr_redirect_matcher_path_map_entry` table |
| 3 | `src/Migration/Migration1748764802CreateRedirectMatcherRegex.php` | Create `tdr_redirect_matcher_regex` table |
| 4 | `src/Migration/Migration1748764803CreateRedirectMatcherProductSuccessor.php` | Create `tdr_redirect_matcher_product_successor` table |
| 5 | `src/Entity/RedirectMatcherPathMap/RedirectMatcherPathMapEntity.php` | Entity class |
| 6 | `src/Entity/RedirectMatcherPathMap/RedirectMatcherPathMapDefinition.php` | Entity definition |
| 7 | `src/Entity/RedirectMatcherPathMap/RedirectMatcherPathMapCollection.php` | Collection class |
| 8 | `src/Entity/RedirectMatcherPathMapEntry/RedirectMatcherPathMapEntryEntity.php` | Entity class |
| 9 | `src/Entity/RedirectMatcherPathMapEntry/RedirectMatcherPathMapEntryDefinition.php` | Entity definition |
| 10 | `src/Entity/RedirectMatcherPathMapEntry/RedirectMatcherPathMapEntryCollection.php` | Collection class |
| 11 | `src/Entity/RedirectMatcherRegex/RedirectMatcherRegexEntity.php` | Entity class |
| 12 | `src/Entity/RedirectMatcherRegex/RedirectMatcherRegexDefinition.php` | Entity definition |
| 13 | `src/Entity/RedirectMatcherRegex/RedirectMatcherRegexCollection.php` | Collection class |
| 14 | `src/Entity/RedirectMatcherProductSuccessor/RedirectMatcherProductSuccessorEntity.php` | Entity class |
| 15 | `src/Entity/RedirectMatcherProductSuccessor/RedirectMatcherProductSuccessorDefinition.php` | Entity definition |
| 16 | `src/Entity/RedirectMatcherProductSuccessor/RedirectMatcherProductSuccessorCollection.php` | Collection class |
| 17 | `src/Resources/config/services.xml` | [MODIFY] Register entity definitions + decorator |
| 18 | `src/TopdataRedirectSW6.php` | [MODIFY] Plugin lifecycle (install, uninstall) |

---

#### [NEW FILE] `src/Migration/Migration1748764800CreateRedirectMatcherPathMap.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Migration;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Migration\MigrationStep;

class Migration1748764800CreateRedirectMatcherPathMap extends MigrationStep
{
    public function getCreationTimestamp(): int
    {
        return 1748764800;
    }

    public function update(Connection $connection): void
    {
        $sql = <<<SQL
        CREATE TABLE IF NOT EXISTS `tdr_redirect_matcher_path_map` (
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
            CONSTRAINT `fk_path_map_sales_channel` FOREIGN KEY (`sales_channel_id`)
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

#### [NEW FILE] `src/Migration/Migration1748764801CreateRedirectMatcherPathMapEntry.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Migration;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Migration\MigrationStep;

class Migration1748764801CreateRedirectMatcherPathMapEntry extends MigrationStep
{
    public function getCreationTimestamp(): int
    {
        return 1748764801;
    }

    public function update(Connection $connection): void
    {
        $sql = <<<SQL
        CREATE TABLE IF NOT EXISTS `tdr_redirect_matcher_path_map_entry` (
            `id` BINARY(16) NOT NULL,
            `path_map_id` BINARY(16) NOT NULL,
            `source_path` VARCHAR(1000) NOT NULL,
            `target_path` VARCHAR(1000) DEFAULT NULL,
            `http_code` INT(3) DEFAULT NULL COMMENT 'Overrides map default_http_code if set',
            `enabled` TINYINT(1) NOT NULL DEFAULT 1,
            `created_at` DATETIME(3) NOT NULL,
            `updated_at` DATETIME(3) DEFAULT NULL,
            PRIMARY KEY (`id`),
            KEY `idx_path_map_id` (`path_map_id`),
            KEY `idx_enabled` (`enabled`),
            CONSTRAINT `fk_path_map_entry_parent` FOREIGN KEY (`path_map_id`)
                REFERENCES `tdr_redirect_matcher_path_map` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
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

#### [NEW FILE] `src/Migration/Migration1748764802CreateRedirectMatcherRegex.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Migration;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Migration\MigrationStep;

class Migration1748764802CreateRedirectMatcherRegex extends MigrationStep
{
    public function getCreationTimestamp(): int
    {
        return 1748764802;
    }

    public function update(Connection $connection): void
    {
        $sql = <<<SQL
        CREATE TABLE IF NOT EXISTS `tdr_redirect_matcher_regex` (
            `id` BINARY(16) NOT NULL,
            `name` VARCHAR(255) NOT NULL,
            `regex` VARCHAR(2000) NOT NULL,
            `replacement` VARCHAR(2000) NOT NULL,
            `http_code` INT(3) NOT NULL DEFAULT 301,
            `priority` INT NOT NULL DEFAULT 0 COMMENT 'Evaluated alongside path map priorities',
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

#### [NEW FILE] `src/Migration/Migration1748764803CreateRedirectMatcherProductSuccessor.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Migration;

use Doctrine\DBAL\Connection;
use Shopware\Core\Framework\Migration\MigrationStep;

class Migration1748764803CreateRedirectMatcherProductSuccessor extends MigrationStep
{
    public function getCreationTimestamp(): int
    {
        return 1748764803;
    }

    public function update(Connection $connection): void
    {
        $sql = <<<SQL
        CREATE TABLE IF NOT EXISTS `tdr_redirect_matcher_product_successor` (
            `id` BINARY(16) NOT NULL,
            `name` VARCHAR(255) NOT NULL,
            `old_product_number` VARCHAR(255) NOT NULL COMMENT 'The legacy product number',
            `new_product_id` BINARY(16) NOT NULL COMMENT 'FK to active successor product',
            `regex` VARCHAR(500) DEFAULT NULL COMMENT 'Optional regex pattern to extract product number from path',
            `source_path` VARCHAR(1000) DEFAULT NULL COMMENT 'Optional exact path mapping trigger',
            `http_code` INT(3) NOT NULL DEFAULT 301,
            `priority` INT NOT NULL DEFAULT 0,
            `enabled` TINYINT(1) NOT NULL DEFAULT 1,
            `created_at` DATETIME(3) NOT NULL,
            `updated_at` DATETIME(3) DEFAULT NULL,
            PRIMARY KEY (`id`),
            KEY `idx_priority` (`priority`),
            KEY `idx_old_product` (`old_product_number`),
            CONSTRAINT `fk_successor_product` FOREIGN KEY (`new_product_id`)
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

#### [NEW FILE] `src/Entity/RedirectMatcherPathMap/RedirectMatcherPathMapEntity.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMap;

use Shopware\Core\Framework\DataAbstractionLayer\Entity;
use Shopware\Core\Framework\DataAbstractionLayer\EntityIdTrait;
use Shopware\Core\System\SalesChannel\SalesChannelEntity;
use Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMapEntry\RedirectMatcherPathMapEntryCollection;

class RedirectMatcherPathMapEntity extends Entity
{
    use EntityIdTrait;

    protected string $name;
    protected int $priority = 0;
    protected int $defaultHttpCode = 301;
    protected int $queryParamsHandling = 0;
    protected bool $enabled = true;
    protected ?string $salesChannelId = null;
    protected ?SalesChannelEntity $salesChannel = null;
    protected ?RedirectMatcherPathMapEntryCollection $entries = null;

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

    public function getEntries(): ?RedirectMatcherPathMapEntryCollection { return $this->entries; }
    public function setEntries(?RedirectMatcherPathMapEntryCollection $entries): void { $this->entries = $entries; }
}
```

---

#### [NEW FILE] `src/Entity/RedirectMatcherPathMap/RedirectMatcherPathMapDefinition.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMap;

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
use Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMapEntry\RedirectMatcherPathMapEntryDefinition;

class RedirectMatcherPathMapDefinition extends EntityDefinition
{
    public const ENTITY_NAME = 'tdr_redirect_matcher_path_map';

    public function getEntityName(): string
    {
        return self::ENTITY_NAME;
    }

    public function getCollectionClass(): string
    {
        return RedirectMatcherPathMapCollection::class;
    }

    public function getEntityClass(): string
    {
        return RedirectMatcherPathMapEntity::class;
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

            new OneToManyAssociationField('entries', RedirectMatcherPathMapEntryDefinition::class, 'path_map_id', 'id'),
        ]);
    }
}
```

---

#### [NEW FILE] `src/Entity/RedirectMatcherPathMap/RedirectMatcherPathMapCollection.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMap;

use Shopware\Core\Framework\DataAbstractionLayer\EntityCollection;

/**
 * @method void add(RedirectMatcherPathMapEntity $entity)
 * @method RedirectMatcherPathMapEntity|null first()
 * @method RedirectMatcherPathMapEntity|null last()
 * @method RedirectMatcherPathMapEntity|null get(string $key)
 */
class RedirectMatcherPathMapCollection extends EntityCollection
{
    protected function getExpectedClass(): string
    {
        return RedirectMatcherPathMapEntity::class;
    }
}
```

---

#### [NEW FILE] `src/Entity/RedirectMatcherPathMapEntry/RedirectMatcherPathMapEntryEntity.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMapEntry;

use Shopware\Core\Framework\DataAbstractionLayer\Entity;
use Shopware\Core\Framework\DataAbstractionLayer\EntityIdTrait;
use Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMap\RedirectMatcherPathMapEntity;

class RedirectMatcherPathMapEntryEntity extends Entity
{
    use EntityIdTrait;

    protected string $pathMapId;
    protected string $sourcePath;
    protected ?string $targetPath = null;
    protected ?int $httpCode = null;
    protected bool $enabled = true;
    protected ?RedirectMatcherPathMapEntity $pathMap = null;

    public function getPathMapId(): string { return $this->pathMapId; }
    public function setPathMapId(string $pathMapId): void { $this->pathMapId = $pathMapId; }

    public function getSourcePath(): string { return $this->sourcePath; }
    public function setSourcePath(string $sourcePath): void { $this->sourcePath = $sourcePath; }

    public function getTargetPath(): ?string { return $this->targetPath; }
    public function setTargetPath(?string $targetPath): void { $this->targetPath = $targetPath; }

    public function getHttpCode(): ?int { return $this->httpCode; }
    public function setHttpCode(?int $httpCode): void { $this->httpCode = $httpCode; }

    public function isEnabled(): bool { return $this->enabled; }
    public function setEnabled(bool $enabled): void { $this->enabled = $enabled; }

    public function getPathMap(): ?RedirectMatcherPathMapEntity { return $this->pathMap; }
    public function setPathMap(?RedirectMatcherPathMapEntity $pathMap): void { $this->pathMap = $pathMap; }
}
```

---

#### [NEW FILE] `src/Entity/RedirectMatcherPathMapEntry/RedirectMatcherPathMapEntryDefinition.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMapEntry;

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
use Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMap\RedirectMatcherPathMapDefinition;

class RedirectMatcherPathMapEntryDefinition extends EntityDefinition
{
    public const ENTITY_NAME = 'tdr_redirect_matcher_path_map_entry';

    public function getEntityName(): string
    {
        return self::ENTITY_NAME;
    }

    public function getCollectionClass(): string
    {
        return RedirectMatcherPathMapEntryCollection::class;
    }

    public function getEntityClass(): string
    {
        return RedirectMatcherPathMapEntryEntity::class;
    }

    protected function defineFields(): FieldCollection
    {
        return new FieldCollection([
            (new IdField('id', 'id'))->addFlags(new PrimaryKey(), new Required()),

            (new FkField('path_map_id', 'pathMapId', RedirectMatcherPathMapDefinition::class))
                ->addFlags(new Required()),
            new ManyToOneAssociationField('pathMap', 'path_map_id', RedirectMatcherPathMapDefinition::class, 'id', false),

            (new StringField('source_path', 'sourcePath'))->addFlags(new Required()),
            new StringField('target_path', 'targetPath'),
            new IntField('http_code', 'httpCode'),
            new BoolField('enabled', 'enabled'),
        ]);
    }
}
```

---

#### [NEW FILE] `src/Entity/RedirectMatcherPathMapEntry/RedirectMatcherPathMapEntryCollection.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMapEntry;

use Shopware\Core\Framework\DataAbstractionLayer\EntityCollection;

/**
 * @method void add(RedirectMatcherPathMapEntryEntity $entity)
 * @method RedirectMatcherPathMapEntryEntity|null first()
 * @method RedirectMatcherPathMapEntryEntity|null last()
 */
class RedirectMatcherPathMapEntryCollection extends EntityCollection
{
    protected function getExpectedClass(): string
    {
        return RedirectMatcherPathMapEntryEntity::class;
    }
}
```

---

#### [NEW FILE] `src/Entity/RedirectMatcherRegex/RedirectMatcherRegexEntity.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherRegex;

use Shopware\Core\Framework\DataAbstractionLayer\Entity;
use Shopware\Core\Framework\DataAbstractionLayer\EntityIdTrait;
use Shopware\Core\System\SalesChannel\SalesChannelEntity;

class RedirectMatcherRegexEntity extends Entity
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

#### [NEW FILE] `src/Entity/RedirectMatcherRegex/RedirectMatcherRegexDefinition.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherRegex;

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

class RedirectMatcherRegexDefinition extends EntityDefinition
{
    public const ENTITY_NAME = 'tdr_redirect_matcher_regex';

    public function getEntityName(): string
    {
        return self::ENTITY_NAME;
    }

    public function getCollectionClass(): string
    {
        return RedirectMatcherRegexCollection::class;
    }

    public function getEntityClass(): string
    {
        return RedirectMatcherRegexEntity::class;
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

#### [NEW FILE] `src/Entity/RedirectMatcherRegex/RedirectMatcherRegexCollection.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherRegex;

use Shopware\Core\Framework\DataAbstractionLayer\EntityCollection;

/**
 * @method void add(RedirectMatcherRegexEntity $entity)
 * @method RedirectMatcherRegexEntity|null first()
 * @method RedirectMatcherRegexEntity|null last()
 */
class RedirectMatcherRegexCollection extends EntityCollection
{
    protected function getExpectedClass(): string
    {
        return RedirectMatcherRegexEntity::class;
    }
}
```

---

#### [NEW FILE] `src/Entity/RedirectMatcherProductSuccessor/RedirectMatcherProductSuccessorEntity.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherProductSuccessor;

use Shopware\Core\Content\Product\ProductEntity;
use Shopware\Core\Framework\DataAbstractionLayer\Entity;
use Shopware\Core\Framework\DataAbstractionLayer\EntityIdTrait;

class RedirectMatcherProductSuccessorEntity extends Entity
{
    use EntityIdTrait;

    protected string $name;
    protected string $oldProductNumber;
    protected string $newProductId;
    protected ?string $regex = null;
    protected ?string $sourcePath = null;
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

    public function getSourcePath(): ?string { return $this->sourcePath; }
    public function setSourcePath(?string $sourcePath): void { $this->sourcePath = $sourcePath; }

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

#### [NEW FILE] `src/Entity/RedirectMatcherProductSuccessor/RedirectMatcherProductSuccessorDefinition.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherProductSuccessor;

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

class RedirectMatcherProductSuccessorDefinition extends EntityDefinition
{
    public const ENTITY_NAME = 'tdr_redirect_matcher_product_successor';

    public function getEntityName(): string
    {
        return self::ENTITY_NAME;
    }

    public function getCollectionClass(): string
    {
        return RedirectMatcherProductSuccessorCollection::class;
    }

    public function getEntityClass(): string
    {
        return RedirectMatcherProductSuccessorEntity::class;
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
            new StringField('source_path', 'sourcePath'),
            (new IntField('http_code', 'httpCode'))->addFlags(new Required()),
            (new IntField('priority', 'priority'))->addFlags(new Required()),
            new BoolField('enabled', 'enabled'),
        ]);
    }
}
```

---

#### [NEW FILE] `src/Entity/RedirectMatcherProductSuccessor/RedirectMatcherProductSuccessorCollection.php`

```php
<?php declare(strict_types=1);

namespace Topdata\TopdataRedirectSW6\Entity\RedirectMatcherProductSuccessor;

use Shopware\Core\Framework\DataAbstractionLayer\EntityCollection;

/**
 * @method void add(RedirectMatcherProductSuccessorEntity $entity)
 * @method RedirectMatcherProductSuccessorEntity|null first()
 * @method RedirectMatcherProductSuccessorEntity|null last()
 */
class RedirectMatcherProductSuccessorCollection extends EntityCollection
{
    protected function getExpectedClass(): string
    {
        return RedirectMatcherProductSuccessorEntity::class;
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

        $connection->executeStatement('DROP TABLE IF EXISTS `tdr_redirect_matcher_product_successor`');
        $connection->executeStatement('DROP TABLE IF EXISTS `tdr_redirect_matcher_regex`');
        $connection->executeStatement('DROP TABLE IF EXISTS `tdr_redirect_matcher_path_map_entry`');
        $connection->executeStatement('DROP TABLE IF EXISTS `tdr_redirect_matcher_path_map`');
    }
}
```

---

### Phase 2.2: Core Redirect Matcher Engine

#### Files to create/modify:

| # | File | Purpose |
|---|------|---------|
| 19 | `src/Decorator/CanonicalRedirectServiceDecorator.php` | [NEW] The unified pipeline decorator |
| 20 | `src/Resources/config/services.xml` | [MODIFY] Register all services |
| 21 | `src/Resources/config/config.xml` | [MODIFY] Plugin configuration |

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
use Symfony\Component\HttpFoundation\Response;
use Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMap\RedirectMatcherPathMapEntity;
use Topdata\TopdataRedirectSW6\Entity\RedirectMatcherRegex\RedirectMatcherRegexEntity;
use Topdata\TopdataRedirectSW6\Entity\RedirectMatcherProductSuccessor\RedirectMatcherProductSuccessorEntity;

class CanonicalRedirectServiceDecorator extends CanonicalRedirectService
{
    private readonly CanonicalRedirectService $inner;
    private readonly EntityRepository $pathMapRepository;
    private readonly EntityRepository $regexRepository;
    private readonly EntityRepository $successorRepository;
    private readonly EntityRepository $seoUrlRepository;

    public function __construct(
        CanonicalRedirectService $inner,
        SystemConfigService $configService,
        ExtensionDispatcher $extensionDispatcher,
        EntityRepository $pathMapRepository,
        EntityRepository $regexRepository,
        EntityRepository $successorRepository,
        EntityRepository $seoUrlRepository,
    ) {
        parent::__construct($configService, $extensionDispatcher);
        $this->inner = $inner;
        $this->pathMapRepository = $pathMapRepository;
        $this->regexRepository = $regexRepository;
        $this->successorRepository = $successorRepository;
        $this->seoUrlRepository = $seoUrlRepository;
    }

    public function getRedirect(Request $request): ?Response
    {
        $requestUri = (string) $request->get('sw-original-request-uri');
        $requestBase = $request->getPathInfo();
        $salesChannelId = $request->get('sw-sales-channel-id');

        // Prevent intercepting core routing blocks
        foreach (['/admin', '/api', '/widgets', '/store-api', '/_profiler'] as $prefix) {
            if (\strpos($requestBase, $prefix) === 0) {
                return $this->inner->getRedirect($request);
            }
        }

        $context = Context::createDefaultContext();
        $pipeline = $this->buildPipeline($salesChannelId, $context);

        foreach ($pipeline as $matcher) {
            if ($matcher instanceof RedirectMatcherPathMapEntity) {
                $entry = $this->matchInPathMap($matcher, $requestUri);
                if ($entry !== null) {
                    $targetPath = $entry->getTargetPath() ?? '/';
                    $httpCode = $entry->getHttpCode() ?? $matcher->getDefaultHttpCode();
                    return new RedirectResponse($this->normalizeTargetPath($targetPath), $httpCode);
                }
            } elseif ($matcher instanceof RedirectMatcherRegexEntity) {
                $targetPath = $this->matchRegex($matcher, $requestUri);
                if ($targetPath !== null) {
                    return new RedirectResponse($this->normalizeTargetPath($targetPath), $matcher->getHttpCode());
                }
            } elseif ($matcher instanceof RedirectMatcherProductSuccessorEntity) {
                $targetPath = $this->matchProductSuccessor($matcher, $requestUri, $context);
                if ($targetPath !== null) {
                    return new RedirectResponse($this->normalizeTargetPath($targetPath), $matcher->getHttpCode());
                }
            }
        }

        return $this->inner->getRedirect($request);
    }

    /**
     * @return array<int, RedirectMatcherPathMapEntity|RedirectMatcherRegexEntity|RedirectMatcherProductSuccessorEntity>
     */
    private function buildPipeline(?string $salesChannelId, Context $context): array
    {
        $maps = $this->pathMapRepository->search(
            (new Criteria())
                ->addFilter(new EqualsFilter('enabled', true))
                ->addFilter(new OrFilter([
                    new EqualsFilter('salesChannelId', $salesChannelId),
                    new EqualsFilter('salesChannelId', null),
                ]))
                ->addSorting(new FieldSorting('priority', 'ASC'))
                ->addAssociations(['entries']),
            $context
        )->getElements();

        $regexes = $this->regexRepository->search(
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

        $pipeline = array_merge($maps, $regexes, $successors);

        \usort($pipeline, function (
            RedirectMatcherPathMapEntity|RedirectMatcherRegexEntity|RedirectMatcherProductSuccessorEntity $a,
            RedirectMatcherPathMapEntity|RedirectMatcherRegexEntity|RedirectMatcherProductSuccessorEntity $b
        ): int {
            return $a->getPriority() <=> $b->getPriority();
        });

        return $pipeline;
    }

    private function matchInPathMap(RedirectMatcherPathMapEntity $map, string $requestUri): ?\Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMapEntry\RedirectMatcherPathMapEntryEntity
    {
        $entries = $map->getEntries();
        if ($entries === null) {
            return null;
        }

        foreach ($entries as $entry) {
            if (!$entry->isEnabled()) {
                continue;
            }

            $sourcePath = $entry->getSourcePath();
            if ($sourcePath === $requestUri || $sourcePath === '/' . \ltrim($requestUri, '/')) {
                return $entry;
            }
        }

        return null;
    }

    private function matchRegex(RedirectMatcherRegexEntity $matcher, string $requestUri): ?string
    {
        $regex = $matcher->getRegex();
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

        $targetPath = \preg_replace($regex, $matcher->getReplacement(), $requestUri);

        if ($targetPath === null || $targetPath === '' || $targetPath === $requestUri) {
            return null;
        }

        return $targetPath;
    }

    private function matchProductSuccessor(RedirectMatcherProductSuccessorEntity $matcher, string $requestUri, Context $context): ?string
    {
        $productNumber = null;

        // Strategy 1: Exact path match
        if ($matcher->getSourcePath() !== null) {
            $srcPath = $matcher->getSourcePath();
            if ($srcPath === $requestUri || $srcPath === '/' . \ltrim($requestUri, '/')) {
                $productNumber = $matcher->getOldProductNumber();
            }
        }

        // Strategy 2: Regex extraction
        if ($productNumber === null && $matcher->getRegex() !== null) {
            $delimiter = '@';
            $regex = $matcher->getRegex();
            if (!\str_starts_with($regex, $delimiter)) {
                $regex = $delimiter . $regex . $delimiter;
            }
            try {
                if (\preg_match($regex, $requestUri)) {
                    $productNumber = \preg_replace($regex, $matcher->getOldProductNumber(), $requestUri);
                    if ($productNumber === null) {
                        return null;
                    }
                }
            } catch (\Throwable) {
                return null;
            }
        }

        // Strategy 3: Substring check
        if ($productNumber === null) {
            $oldNum = $matcher->getOldProductNumber();
            if (\str_contains($requestUri, $oldNum)) {
                $productNumber = $oldNum;
            }
        }

        if ($productNumber === null) {
            return null;
        }

        $newProductId = $matcher->getNewProductId();

        $criteria = new Criteria();
        $criteria->addFilter(new EqualsFilter('routeName', 'frontend.detail.page'));
        $criteria->addFilter(new EqualsFilter('foreignKey', $newProductId));
        $criteria->addFilter(new EqualsFilter('isCanonical', true));
        $criteria->addFilter(new EqualsFilter('isDeleted', false));
        $criteria->setLimit(1);

        $seoUrl = $this->seoUrlRepository->search($criteria, $context)->first();

        if ($seoUrl === null) {
            return '/detail/' . $newProductId;
        }

        $path = $seoUrl->getSeoPathInfo();
        if ($path === null || $path === '') {
            return '/detail/' . $newProductId;
        }

        return '/' . \ltrim($path, '/');
    }

    private function normalizeTargetPath(string $targetPath): string
    {
        if (\str_starts_with($targetPath, 'http:') || \str_starts_with($targetPath, 'https:')) {
            return $targetPath;
        }

        if (\str_starts_with($targetPath, 'www.')) {
            return 'http://' . $targetPath;
        }

        if (!\str_starts_with($targetPath, '/')) {
            return '/' . $targetPath;
        }

        return $targetPath;
    }
}
```

---

#### [MODIFY] `src/Resources/config/services.xml`

```xml
<?xml version="1.0" ?>
<container xmlns="http://symfony.com/schema/dic/services"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xsi:schemaLocation="http://symfony.com/schema/dic/services http://symfony.com/schema/dic/services/services-1.0.xsd">

    <services>
        <!-- Entity Definitions -->
        <service id="Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMap\RedirectMatcherPathMapDefinition">
            <tag name="shopware.entity.definition" entity="tdr_redirect_matcher_path_map"/>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Entity\RedirectMatcherPathMapEntry\RedirectMatcherPathMapEntryDefinition">
            <tag name="shopware.entity.definition" entity="tdr_redirect_matcher_path_map_entry"/>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Entity\RedirectMatcherRegex\RedirectMatcherRegexDefinition">
            <tag name="shopware.entity.definition" entity="tdr_redirect_matcher_regex"/>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Entity\RedirectMatcherProductSuccessor\RedirectMatcherProductSuccessorDefinition">
            <tag name="shopware.entity.definition" entity="tdr_redirect_matcher_product_successor"/>
        </service>

        <!-- Core Decorator -->
        <service id="Topdata\TopdataRedirectSW6\Decorator\CanonicalRedirectServiceDecorator"
                 decorates="Shopware\Core\Framework\Routing\CanonicalRedirectService">

            <argument type="service" id="Topdata\TopdataRedirectSW6\Decorator\CanonicalRedirectServiceDecorator.inner"/>
            <argument type="service" id="Shopware\Core\System\SystemConfig\SystemConfigService"/>
            <argument type="service" id="Shopware\Core\Framework\Extensions\ExtensionDispatcher"/>
            <argument type="service" id="tdr_redirect_matcher_path_map.repository"/>
            <argument type="service" id="tdr_redirect_matcher_path_map_entry.repository"/>
            <argument type="service" id="tdr_redirect_matcher_regex.repository"/>
            <argument type="service" id="tdr_redirect_matcher_product_successor.repository"/>
            <argument type="service" id="seo_url.repository"/>
        </service>

        <!-- CLI Commands -->
        <service id="Topdata\TopdataRedirectSW6\Command\ImportRedirectCommand">
            <argument type="service" id="tdr_redirect_matcher_path_map.repository"/>
            <argument type="service" id="tdr_redirect_matcher_path_map_entry.repository"/>
            <argument type="service" id="Doctrine\DBAL\Connection"/>
            <tag name="console.command"/>
        </service>

        <service id="Topdata\TopdataRedirectSW6\Command\ListRulesCommand">
            <argument type="service" id="tdr_redirect_matcher_path_map.repository"/>
            <argument type="service" id="tdr_redirect_matcher_regex.repository"/>
            <tag name="console.command"/>
        </service>
    </services>
</container>
```

---

#### [MODIFY] `src/Resources/config/config.xml`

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
</config>
```

---

### Phase 2.3: Admin UI (Vue.js)

The administration module reflects the updated matcher entity models.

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
│       ├── page/
│       │   ├── topdata-redirect-overview/
│       │   │   ├── index.js
│       │   │   └── index.html.twig
│       │   ├── topdata-redirect-path-map-detail/
│       │   │   ├── index.js
│       │   │   └── index.html.twig
│       │   ├── topdata-redirect-regex-detail/
│       │   │   ├── index.js
│       │   │   └── index.html.twig
│       │   └── topdata-redirect-product-successor-detail/
│       │       ├── index.js
│       │       └── index.html.twig
│       └── component/
│           ├── topdata-redirect-grid/
│           │   ├── index.js
│           │   └── index.html.twig
```

**Key features of each page:**

**Overview page:**
- Three pipeline sections: "Path Maps", "Regex Rules", and "Product Successor Rules".
- Each section features a sortable grid showing priority columns.
- Supports drag-and-drop mechanics to reorder rule priority.

**Path Map detail page:**
- Management of map metadata (name, priority, default HTTP code, query parameter handling, sales channel isolation).
- Nested grid representing standard `RedirectMatcherPathMapEntry` listings.
- Support for inline editing and creation of manual mapping rows.

**Regex detail page:**
- Inputs for matcher regex, translation replacement, HTTP status codes, and priority sorting.

**Product Successor detail page:**
- Association inputs mapping a custom legacy product number to a dynamic product target within Shopware's standard catalog.

Compile the assets utilizing:
```bash
composer build:js:admin
```

---

### Phase 2.4: CLI Commands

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
    description: 'Import redirects from ScopPlatformRedirecter plugin into Path Maps'
)]
class ImportRedirectCommand extends Command
{
    public function __construct(
        private readonly EntityRepository $pathMapRepository,
        private readonly EntityRepository $entryRepository,
        private readonly Connection $connection,
    ) {
        parent::__construct();
    }

    protected function configure(): void
    {
        $this->addOption('dry-run', null, InputOption::VALUE_NONE, 'Count records without modifying the database');
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        CliLogger::setCliStyle($input, $output);
        CliLogger::title('Import Legacy Redirects');

        $schema = $this->connection->createSchemaManager();
        if (!$schema->tablesExist(['scop_platform_redirecter_redirect'])) {
            CliLogger::warning('Table scop_platform_redirecter_redirect was not detected. Skipping import.');
            return Command::SUCCESS;
        }

        $count = (int) $this->connection->fetchOne(
            'SELECT COUNT(*) FROM scop_platform_redirecter_redirect WHERE enabled = 1'
        );

        if ($count === 0) {
            CliLogger::info('No enabled redirects found to import.');
            return Command::SUCCESS;
        }

        CliLogger::info("Detected {$count} active legacy redirects to process.");

        if ($input->getOption('dry-run')) {
            return Command::SUCCESS;
        }

        $mapId = Uuid::randomHex();
        $this->pathMapRepository->create([[
            'id' => $mapId,
            'name' => 'Imported from ScopPlatformRedirecter',
            'priority' => 0,
            'defaultHttpCode' => 301,
            'queryParamsHandling' => 0,
            'enabled' => true,
        ]], Context::createDefaultContext());

        $rows = $this->connection->fetchAllAssociative(
            'SELECT sourceURL, targetURL, httpCode, enabled 
             FROM scop_platform_redirecter_redirect WHERE enabled = 1'
        );

        $batchSize = 100;
        $batches = \array_chunk($rows, $batchSize);
        $imported = 0;

        foreach ($batches as $batch) {
            $items = [];
            foreach ($batch as $row) {
                $items[] = [
                    'id' => Uuid::randomHex(),
                    'pathMapId' => $mapId,
                    'sourcePath' => $row['sourceURL'],
                    'targetPath' => $row['targetURL'],
                    'httpCode' => $row['httpCode'] ? (int) $row['httpCode'] : null,
                    'enabled' => (bool) $row['enabled'],
                ];
            }
            $this->entryRepository->create($items, Context::createDefaultContext());
            $imported += \count($items);
            CliLogger::progress($imported, $count, 'Importing redirect mappings');
        }

        CliLogger::success("Import completed: {$imported} mappings stored under Path Map ID '{$mapId}'.");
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
    description: 'List all active redirect matchers ordered by pipeline priority'
)]
class ListRulesCommand extends Command
{
    public function __construct(
        private readonly EntityRepository $pathMapRepository,
        private readonly EntityRepository $regexRepository,
    ) {
        parent::__construct();
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        CliLogger::setCliStyle($input, $output);
        CliLogger::title('Active Matcher Pipeline');

        $context = Context::createDefaultContext();

        $maps = $this->pathMapRepository->search(
            (new Criteria())
                ->addFilter(new EqualsFilter('enabled', true))
                ->addSorting(new FieldSorting('priority', 'ASC'))
                ->addAssociations(['entries']),
            $context
        );

        $regexes = $this->regexRepository->search(
            (new Criteria())
                ->addFilter(new EqualsFilter('enabled', true))
                ->addSorting(new FieldSorting('priority', 'ASC')),
            $context
        );

        $pipeline = [];
        foreach ($maps as $map) {
            $pipeline[] = [
                'type' => 'PATH_MAP',
                'priority' => $map->getPriority(),
                'name' => $map->getName(),
                'count' => $map->getEntries()?->count() ?? 0
            ];
        }
        foreach ($regexes as $regex) {
            $pipeline[] = [
                'type' => 'REGEX',
                'priority' => $regex->getPriority(),
                'name' => $regex->getName(),
                'pattern' => $regex->getRegex()
            ];
        }

        \usort($pipeline, fn(array $a, array $b) => $a['priority'] <=> $b['priority']);

        if (empty($pipeline)) {
            CliLogger::info('Pipeline is empty. No matchers are configured.');
            return Command::SUCCESS;
        }

        foreach ($pipeline as $item) {
            $label = \sprintf('[%s] priority=%d  %s', $item['type'], $item['priority'], $item['name']);
            if ($item['type'] === 'PATH_MAP') {
                $label .= \sprintf(' (%d exact paths)', $item['count']);
            } else {
                $label .= \sprintf('  → Pattern: "%s"', $item['pattern']);
            }
            CliLogger::writeln($label);
        }

        return Command::SUCCESS;
    }
}
```

---

### Phase 2.5: Verification & Testing

#### Test Suites (PHPUnit)

Generate test scenarios inside `tests/Decorator/CanonicalRedirectServiceDecoratorTest.php`:

1. **Priority Pipeline Ordering Test**: Verifies that the registry of path maps and regex matchers correctly merges and respects the designated `priority` ranking.
2. **Exact Path Mapping Test**: Confirms a registered exact path triggers a redirect and maps to the precise path configuration.
3. **Regex Matching Test**: Evaluates replacement placeholders (e.g., matching `$1` variables) and regex patterns.
4. **Sales Channel Isolation Test**: Verifies that matchers configured for specific sales channel boundaries do not trigger redirects on other Sales Channels.
5. **No-Match Fallback Handling**: Confirms that when no custom matcher intercepts a request, control defaults back to the core framework canonical implementation.
6. **Robustness on Malformed Rules**: Confirms that bad or invalid regex patterns inside the database fail gracefully, preventing store downtime.

---

## Future Improvement Ideas

### 1. Redis Rule-Hit Counting
For larger shops requiring performance metrics and redirect auditing, an optional Redis-backed hit counter can be introduced.
- **Tracking Key Design:** Counts increments directly within Redis cache to avoid heavy database writes on high-volume routes using: `tdr:hit:{matcher_type}:{id}`.
- **Command Management:** An optional console tool (`topdata:redirect:hit-stats`) to examine match frequencies or reset cache layers.
- **Failure Tolerance:** Graceful degradation logic ensuring pipeline routing survives a Redis outage without disruption.

### 2. Category Matchers (`RedirectMatcherCategory`)
An additional pipeline peer mapping legacy category structure formats into active Shopware structural categories, resolving the dynamic category canonical target dynamically inside the matching decorator.



