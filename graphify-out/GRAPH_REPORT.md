# Graph Report - m2-backend-widget  (2026-12-28)

## Corpus Check
- 97 files · ~49,553 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 41 file(s) not represented in the graph (top: .csv 24, .xml 8, .phtml 5)

## Summary
- 1088 nodes · 2796 edges · 80 communities (11 shown, 69 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 24 edges (avg confidence: 0.9)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `72d864d2`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Magento\Framework\Data\Form\Element\Fieldset
- FeWeDev\Base\Variables
- Grid
- Form
- Edit
- Magento\Framework\DataObject
- Magento\Framework\Escaper
- Table
- require
- Base
- Search
- Grid
- Changelog
- Block/Grid.php
- Form/Container.php
- Ajax
- Magento\Framework\Data\Collection\AbstractDb
- Grid
- GroupBy
- GroupByTest.php
- Fields
- FeWeDev\Base\Arrays
- ci.yml
- Magento\Backend\Block\Template
- Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection
- DateIso.php
- LayoutArguments
- Back
- Submit
- Store
- Container
- Form
- Add
- LayoutArgumentsTest
- Term
- Edit
- Tab
- Content
- Index
- Add
- requirejs-config.js

## God Nodes (most connected - your core abstractions)
1. `Form` - 132 edges
2. `Grid` - 105 edges
3. `Form` - 88 edges
4. `Grid` - 77 edges
5. `Edit` - 34 edges
6. `Table` - 27 edges
7. `Base` - 26 edges
8. `Session` - 26 edges
9. `require` - 23 edges
10. `Ajax` - 21 edges

## Surprising Connections (you probably didn't know these)
- `Security` --references--> `GroupBy`  [INFERRED]
  CHANGELOG.md → src/Block/Grid/GroupBy.php
- `Breaking changes` --references--> `MassDelete`  [INFERRED]
  CHANGELOG.md → src/Controller/Backend/Object/MassDelete.php
- `Admin pages of objects` --references--> `MassDelete`  [INFERRED]
  README.md → src/Controller/Backend/Object/MassDelete.php
- `Admin pages of objects` --references--> `MassExport`  [INFERRED]
  README.md → src/Controller/Backend/Object/MassExport.php
- `Security` --references--> `Ajax`  [INFERRED]
  CHANGELOG.md → src/Controller/Backend/Object/Tab/Ajax.php

## Import Cycles
- None detected.

## Communities (80 total, 69 thin omitted)

### Community 1 - "FeWeDev\Base\Variables"
Cohesion: 0.06
Nodes (16): Values, Fields, Reset, Index, TypeValues, Values, Base, Add (+8 more)

### Community 4 - "Edit"
Cohesion: 0.06
Nodes (6): Breaking changes, OnInsert, Edit, MassExport, Save, View

### Community 5 - "Magento\Framework\DataObject"
Cohesion: 0.08
Nodes (11): Store, Categories, Customer, CustomerGroup, Description, EscapedValues, Product, ProductOption (+3 more)

### Community 6 - "Magento\Framework\Escaper"
Cohesion: 0.10
Nodes (8): Value, Wysiwyg, Autocomplete, Back, Discount, Integer, Number, Price

### Community 7 - "Table"
Cohesion: 0.08
Nodes (3): Grid, Index, Table

### Community 8 - "require"
Cohesion: 0.05
Nodes (37): authors, autoload, files, psr-4, description, homepage, keywords, license (+29 more)

### Community 9 - "Base"
Cohesion: 0.08
Nodes (10): Access, Admin pages of objects, Autocomplete fields, Grid columns, Infrangible Backend Widget, Installation, License, Requirements (+2 more)

### Community 10 - "Search"
Cohesion: 0.13
Nodes (4): Value, Search, ValueTest, SearchTest

### Community 12 - "Changelog"
Cohesion: 0.09
Nodes (21): 4.0.0, 4.0.1, 4.0.2, 4.0.3, 4.0.4, 4.0.5, 4.0.6, 4.0.7 (+13 more)

### Community 18 - "GroupBy"
Cohesion: 0.20
Nodes (3): GroupBy, GroupByTest, TestGroupBy

### Community 23 - "ci.yml"
Cohesion: 0.18
Nodes (10): jobs, module, uses, name, on, pull_request, push, permissions (+2 more)

## Knowledge Gaps
- **69 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Grid` connect `Grid` to `Magento\Framework\Data\Form\Element\Fieldset`, `FeWeDev\Base\Variables`, `Grid`, `Block/Grid.php`, `Form/Container.php`, `Magento\Framework\Data\Collection\AbstractDb`, `GroupBy`, `FeWeDev\Base\Arrays`, `._prepareColumns`, `Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection`, `LayoutArguments`, `.getFieldsBlock`, `.addAddressAttributeCodeColumn`, `.addAttributeSortByColumn`, `.addCategoriesColumn`, `.addCmsBlockColumn`, `.addCountryColumn`, `.addCustomerAttributeCodeColumn`, `.addCustomerGroupColumn`, `.addCustomerGroupsColumn`, `.addDatetimeColumn`, `.addDescriptionColumn`, `.addEavAttributeColumn`, `.addEavAttributeValueColumn`, `.addEavEntityTypeColumn`, `.addNumberColumnWithFilter`, `.addOperatorColumn`, `.addOptionsColumn`, `.addOptionsColumnWithFilterConditionAndFrame`, `.addOptionsColumnWithFrame`, `.addPaymentActiveMethods`, `.addPriceColumn`, `.addProductNameColumn`, `.addProductOptionColumn`, `.addRegionColumn`, `.addStoreColumn`, `.addStoreStructureColumn`, `.addTemplateColumn`, `.addTextColumn`, `.addWebsiteNameColumn`, `.addYesNoColumn`, `.addYesNoColumnWithFilterCondition`?**
  _High betweenness centrality (0.187) - this node is a cross-community bridge._
- **Should `Magento\Framework\Data\Form\Element\Fieldset` be split into smaller, more focused modules?**
  _Cohesion score 0.07151515151515152 - nodes in this community are weakly interconnected._
- **Why does `Edit` connect `Edit` to `FeWeDev\Base\Variables`, `Base`?**
  _High betweenness centrality (0.102) - this node is a cross-community bridge._
- **Should `FeWeDev\Base\Variables` be split into smaller, more focused modules?**
  _Cohesion score 0.0606942889137738 - nodes in this community are weakly interconnected._
- **Why does `Base` connect `Base` to `FeWeDev\Base\Variables`, `Edit`, `Table`?**
  _High betweenness centrality (0.090) - this node is a cross-community bridge._
- **Should `Grid` be split into smaller, more focused modules?**
  _Cohesion score 0.06337222603523221 - nodes in this community are weakly interconnected._
- **Should `Form` be split into smaller, more focused modules?**
  _Cohesion score 0.06677215189873417 - nodes in this community are weakly interconnected._