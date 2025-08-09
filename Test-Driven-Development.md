Test Driven Development (TDD) is the practice of writing tests before you write any code. Then only write the code necessary to pass the test before moving on.

The reason we do this, is because it makes sure that we have a well tested application. It gives us an extremely high confidence in our changes so we know that we did not break other functionality and it makes it less likely that we have a security vulnerability.

TDD also helps us to architect our features better before we write code, so we don't have to do a bunch of rework when we realize we missed something.

# Getting Started

## Create your test file

``php artisan make:test Feature/FeaturePageTest``

Keep the tests organized around your feature, so if your feature is a Blog, name your test files ``Blog/BlogIndexTest`` and ``Blog/BlogShowTest``. 

**Important** - The test files **MUST** end with the word ``Test`` for them to be run.

## Plan your tests

I like to just add a bunch of comments in the test file with a short description of what tests I need. For instance, I'll have this: 

```php
<?php

// The Create button is displayed on the Index page

// Load the page and views

// Loads the Livewire component for displaying the form

// Display the form submit button

// The form data saves

// Handle input validation

// Handle page permissions
// - Display a 404 instead of permission denied
// - Members cannot view the page
// - All officers can view the page
// - Crew Members cannot view the page
// - Jr Crew and above with the 'Meeting Secretary' role can view the page
```

## Plan Describe Group Sections

The Pest testing framework allows you to group tests together. Use these however you need to for adding structure to your tests. I break mine up into sections like _Page loading_, _Page Permissions_, _Livewire Components_, and _Functionality_.

As you do this, you will likely refine your test ideas so just update those here.

```php
<?php

describe('Meeting Create - Loading', function () {
    // The Create button is displayed on the Index page

    // Load the page and views
});

describe('Meeting Create - Livewire Display Form Component', function () {
    // Loads the Livewire component for displaying the Create Modal

    // The modal includes the submit button
});

describe('Meeting Create - Functionality', function () {
    // The form data saves

    // Handle input validation

    // On form save redirect to meeting.show
});

describe('Meeting Create - Permisisons and Security', function () {
    // Handle page permissions
    // - Display a 404 instead of permission denied
    // - Members cannot view the page
    // - All officers can view the page
    // - Crew Members cannot view the page
    // - Jr Crew and above with the 'Meeting Secretary' role can view the page
});
```