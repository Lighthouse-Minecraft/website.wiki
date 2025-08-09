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

## Create Your Test Outlines

With Pest you can create a test here and just mark it as ``todo()``.

To assign yourself use ``todo(assignee: 'jonzenor')`` using your GitHub username. 

You can also assign the tests to a specific Issue number using ``todo(issue: 123)``.

When you mark a test, or a describe section, as todo, those tests will not be run.

Adding these organization tags makes it so we can quickly find related tests.

```php
<?php

describe('Meeting Create - Loading', function () {

    it('has a button on the meeting.index page that links to it')->todo();

    it('loads successfully with its view')->todo();

})->todo(assignee: 'jonzenor', issue: 13);

describe('Meeting Create - Livewire Display Form Component', function () {

    it('includes the livewire Create Meeting modal')->todo();

    it('includes a submit button on the form')->todo();

})->todo(assignee: 'jonzenor', issue: 13);

describe('Meeting Create - Functionality', function () {

    it('submits form data without error')->todo();

    it('saves the form data')->todo();

    it('validates user input')->todo();

    it('redirects to meeting.show after saving')->todo();

})->todo(assignee: 'jonzenor', issue: 13);

describe('Meeting Create - Permissions and Security', function () {
    // Handle page permissions
    // - Display a 404 instead of permission denied
    // - Members cannot view the page
    // - All officers can view the page
    // - Crew Members cannot view the page
    // - Jr Crew and above with the 'Meeting Secretary' role can view the page
})->todo(assignee: 'jonzenor', issue: 13);
```

You can just do this step as you go for each test instead of all at once if you want.

## Write Your Test and GO!

The general setup of a test is in 3 parts. Arrange, Act, Assert. Basically set up what you need for the test starting conditions first, then run the test, then Assert, or verify, that you got the results that you're expecting.

Change the ``todo()`` on the ``describe()`` that you will be working on to ``wip()`` (Work In Progress), and do the same for the specific test you're working on.

```php
<?php

# Don't forget your includes
use App\Models\Meeting;
use function Pest\Laravel\get;

describe('Meeting Create - Loading', function () {

    it('has a button on the meeting.index page that links to it', function () {
        loginAsAdmin();

        # Create a meeting instance to appear on the index page
        $meeting = Meeting::factory()->create();

        # get() will basically say "go to this route"
        get(route('meeting.index'))
            # assertSee() simply means that what you're looking for shows up in the HTML somewhere on that page
            ->assertSee(route('meeting.show', $meeting));
    })->wip();

    # We only focus on one test at a time, so leave this one as a todo()
    it('loads successfully with its view')->todo();

# Mark the whole describe section as a Work in Progress
})->wip(assignee: 'jonzenor', issue: 13);

```

## Run Your Test

When developing it's way faster to only run the tests in the one Test File that you're working on. Use the ``--filter`` to specify that file.

``php artisan test --filter FeaturePageTest`` where _FeaturePageTest_ is your Test File, (i.e. ``BlogIndexTest`` or ``BlogCreateTest``).

If following TDD practices, this test should fail, because you have not written the code for it yet!

## Write Your Code

Now that you have a failing test, go write the code needed to make it pass. Bare minimum code! No style, design, nothing extra, just get what you need on the page.

Then after you add your code, run the test again and make sure it passes. Also make sure you didn't break any other tests in the process.

Once all tests in your Test File pass, move on to the final step.

## Refactor Your Code!

Alright, you wrote the bare bones version of your feature, and all of your tests pass, great! 

Now refactor your code to add the pieces that are part of what you did but are not testable. For instance, you may have just verified that all of the Blog Post Names display on the page, but you didn't style it. 

We don't really need to test that you are putting this in a ``<flux:card>`` or ``<flux:accordion>`` or just a plain old ``<div>``. We don't really need to test that you are adding css classes to it. So go add that stuff now.

**BUT NO LOGIC**! All logic should be added via the TDD process. If you realize you need to add logic, such as pagination, or filtering certain records for certain users, then that goes into a new test.

After you are done refactoring, **Run the tests again!** Double check that everything is still green and that you didn't break anything accidentally.

That's it, now move on to the next test.

# Helpers and Info

## loginAsAdmin()

You can run loginAsAdmin() to create an admin user and perform the test as if it's that user.

Use admin for all testing unless specifically testing another permission set for something. Each test should only focus on one thing, so rule out permissions during most testing by just using admin.

## Factories

A Factory will create fake data for you with the correct structure for your models. This way we don't have to spend time creating realistic data manually as we go.

You can use ``php artisan make:factory ModelFactory --model Model`` to create a factory file for your model.