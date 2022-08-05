# Commit and pull request messages

When writing commit and pull request messages, please stick to the guidelines on this page where possible.

## Start with a verb

Each commit or pull request message should start with a verb, such as "changed," "fixed," or "updated."

✅ : `Fixed JS bug causing contact form to double post` \
🚫 : `The JS contact form bug is fixed`

## Use past tense

Rivet commit and pull request messages appear in bulleted lists on the [Rivet changelog](https://rivet.iu.edu/components/information/changelog/). Use past tense to ensure the bulleted lists make sense to the reader.

✅ : `Updated footer text to comply with new WCAG guidelines` \
🚫 : `Updates footer text to comply with new WCAG guidelines`

## Don't use periods

Avoid periods at the end of commit messages. The IU editorial style guide asks that websites leave periods off bulleted list items in most situations. Additionally, leaving periods off the end of commit messages makes it easier for appropriate punctuation to be added later, such as commas.

✅ : `Added missing parenthesis to modal open() function declaration` \
🚫 : `Added missing parenthesis to modal open() function declaration.`

## Clearly and specifically describe what you changed

It should be clear from the commit message what you changed in the code. Be specific about what your commit covers, even if it means adding a few more words to the message.

✅ : `Fixed bug preventing course filter dropdown menu from opening on mobile` \
🚫 : `Fixed course dropdown`

## Avoid the word "and" by keeping commits narrow in scope

If your commit message includes the word "and" (or a semicolon), consider whether you could have split up the work into smaller, more specific commits. 

Of course, this is extremely subjective, but in general you're encouraged to ask yourself if you're combining too many different changes into a single commit.

✅ : `Added blog post announcing panel component deprecation` \
✅ : `Updated IU copyright year in footer to 2019` \
🚫 : `Added blog post announcing panel component deprecation and updated IU copyright text in footer to 2019`

## Always include a pull request description

Each pull request should clearly lay out in the description what the code changes address. When possible, use [GitHub's built-in issue referencing](https://help.github.com/en/articles/autolinked-references-and-urls).