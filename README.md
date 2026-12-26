# ScreenTwin example

A small login page that is checked by [ScreenTwin](https://github.com/lisagh/screentwin) on every pull request. Fernway is a made-up product.

## See it catch a mistake

[Pull request 1](https://github.com/lisagh/screentwin-example/pull/1) changes the brand color from green to blue. The change looks complete, but the phone style sheet has the old green written into it, so the "Log in" button is blue on a desktop and still green on a phone.

The check fails and names the button and both colors. **That pull request fails on purpose and stays open as a demonstration.**

## How it is set up

- [`site/tokens.css`](site/tokens.css) holds the shared colors.
- [`site/mobile.css`](site/mobile.css) has one hard-coded color. This is the mistake waiting to happen.
- [`.github/workflows/screentwin.yml`](.github/workflows/screentwin.yml) starts the page and checks it at desktop and phone size.

## Try it on your own project

Copy the workflow file, then change the command that starts your site and the addresses to check. See [all settings](https://github.com/lisagh/screentwin#check-web-pages-on-every-pull-request).

To try it here first, fork this repository, turn on Actions in your fork, and change a color in `site/tokens.css` in a pull request.

## License

[Apache License 2.0](LICENSE)
