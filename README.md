# k4but0s4n/homebrew-tap

Homebrew casks for [Tunnels](https://github.com/k4but0s4n/tunnels), a macOS
menu bar app that keeps SSH tunnels up without getting you banned.

```sh
brew trust k4but0s4n/tap      # once: Homebrew asks you to trust taps that aren't its own
brew install --cask k4but0s4n/tap/tunnels
```

This installs `Tunnels.app` and the `tunnels` command. Tunnels updates itself
(signed updates through Sparkle), so `brew upgrade` leaves it alone unless you
pass `--greedy`.

The cask's source lives in the main repository, in
[`packaging/homebrew/tunnels.rb`](https://github.com/k4but0s4n/tunnels/blob/main/packaging/homebrew/tunnels.rb),
and is copied here at each release.
