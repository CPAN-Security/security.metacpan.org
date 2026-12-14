# Contributing to CPANSec

Thank you for caring about the security of the Perl and CPAN ecosystems and distributions!

To join the conversation you can connect to one of [our channels listed on our website](https://security.metacpan.org/).
Share with us if you are interested in working on any specific topics or efforts, and let's take it from there!


# How to contribute changes to the CPANSec website itself

This website runs on GitHub Pages, and uses Ruby's _Jekyll_ gem for generating static pages.

## Installing `ruby` and `gem`

### Debian-based (apt)

```
apt install ruby ruby-dev gem
```

### Arch (pacman)

```
pacman -S ruby rubygems
```

## Installing Jekyll

```
gem install jekyll bundler
```

## Installing website dependencies

```
bundler install
```

## Testing the website

```
bundler exec jekyll serve
```

# Other notes

Some templates include a string like this: `<!-- 7f9309c2 -->`.
This is a debugging help. The number is an adler32 checksum of the path and filename, relative to the repository root.
The `xrdadler32` tool can be found on Debian-based systems in the `xrootd-client` package.

```bash
echo -n _includes/page__date.html | xrdadler32
# 7f9309c2 -
```
