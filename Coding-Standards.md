These are the standards that we should be trying to conform to to make sure we are all on the same page for how we are doing things.

# Naming Formats

For the most part these are the PHP / Laravel standards used, and we're just following them.

* Git Branch Names = kebab-case
* Variable Names = camelCase
* Class Names = PascalCase
* Method Names = PascalCase

# PHP Styles

We're following Lavael styles which is PSR 12. Don't worry, you don't need to know what this is, just use ``./vendor/bin/pint`` and it will check it for you. 

# Categories & Tags

## Categories
Each object is only allowed to belong to a single category. That category should be stored in a ``category_id`` field on the object.

## Tags
Tags, however, are more abundant. An object can have multiple tags associated with it, so store that relationship in a pivot table.