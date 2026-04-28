# SARIF-compatible Tools

## Adding software

To add or update software on the website, clone this Git
repository and update `index.md` with a line under the appropriate
section, keeping entries in alphabetical order.

The line must be formatted as:
```
| [Software Name](URL) | Short description | [YYYY-MM-DD / X.X.X](URL) |
```

For the third/fourth field (the date and version number), the
value should refer to the first release of the software available
with SARIF support, with a link to the release notes for that version.

If a version is not available, just include a date and link to the
commit when SARIF support was added.

Once your entry is complete, commit your changes, push to your
cloned repo, and then submit a pull request to this repository.
If you do not have a GitHub account, e-mail your diff to
[estetus@gmail.com](mailto:estetus@gmail.com).
Once your change is merged, the website will be automatically
rebuilt within a few minutes.

## Testing changes

If you are making extensive changes to the output and want to
verify them in a browser before committing, you can setup a Jekyll
environment with:

	$ jekyll serve

And then visit [http://127.0.0.1:4000/](http://127.0.0.1:4000/).
