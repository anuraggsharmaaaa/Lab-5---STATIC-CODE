1. Which issues were the easiest to fix, and which were the hardest? Why?

Easiest:

The eval() line that Bandit found was a no-brainer. It's obviously dangerous, so just deleting it was an easy fix.

Flake8's style complaints. Things like a log message being too long or extra spaces at the end of a line were simple to fix, just a bit tedious to go back and clean up.

Hardest:

The hardest part was definitely untangling the global variable in the load_data function.

It wasn't a simple one-line fix; I had to change the function's core logic to actually return the data it loaded.

This also meant I had to go back to main() and update how it called load_data to properly initialize the stock_data variable. It felt like I was fixing the code's design, not just a typo.



2. Did the static analysis tools report any false positives? If so, describe one example.

Honestly, no. I didn't find any real false positives.

At first, Pylint's snake_case complaints (like addItem vs. add_item) or Flake8's obsession with whitespace felt really nitpicky.

But, they weren't wrong, just strict about enforcing a style guide.

Even Bandit's warning about the try...except...pass in remove_item was spot on. We changed it to log the KeyError, which is way better for debugging than just silently ignoring it.



3. How would you integrate static analysis tools into your actual software development workflow?

I'd use them in two main places:

Local Development:

I'd set up a pre-commit hook to automatically run the fast tools, like Flake8 and Bandit.

This would stop me from even committing sloppy or insecure code in the first place, catching errors before they ever leave my machine.

Continuous Integration (CI):

I'd put the heavy-duty Pylint check in the CI pipeline (like in GitHub Actions).

This would run on every single pull request and act as an automated quality gate, blocking bad merges and ensuring everyone follows the same standards.




4. What tangible improvements did you observe in the code quality, readability, or potential robustness after applying the fixes?

The difference was huge.

Robustness: The code is way less fragile now.

It won't crash if a file is missing or if we try to remove an item that isn't there (thanks to fixing the bare except).

Using with open means no more file leaks.

Fixing the logs=[] default argument bug in add_item prevents those weird, hard-to-trace errors where data leaks between function calls.

Readability: It's just plain easier to read.

The function names are consistent (snake_case).

Using .items() for loops is cleaner and more Pythonic.

The whole file just looks more professional and is easier to follow.

Security: This one's obvious.

Getting rid of that eval() call closed a massive security hole.
