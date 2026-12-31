<div align="center">

<a href="https://www.pewplay.com/"><img src="banner.png" alt="PewPlay – free browser games. No downloads. No sign-ups. Just play." width="100%"></a>

**[Play now](https://www.pewplay.com/)** · **[All categories](https://www.pewplay.com/categories/)** · **[Embed a game](#put-a-game-on-your-website)** · **[Contact](https://www.pewplay.com/contact/)**

</div>

## About

PewPlay is a collection of free games that run directly in the browser. There is nothing to install and no account to create: open a game and play, on desktop, tablet or phone.

You will find puzzle, card, board, arcade, sports and word games, and many of them can be played with a friend on the same device or online.

Every game is made by PewPlay, an independent project created, developed and run by Alessandro Masone in Italy.

## Put a game on your website

You can add any PewPlay game to your site for free. The game stays up to date by itself and you have nothing to host.

1. Open the game on [pewplay.com](https://www.pewplay.com/) and look at its address: in `www.pewplay.com/snake/` the name is `snake`.
2. Copy this code and replace `snake` and `Snake` with the name and the title of your game.
3. Paste it into the HTML of your page.

```html
<iframe src="https://www.pewplay.com/snake/embed/"
  title="Snake by PewPlay" loading="lazy"
  allow="fullscreen; autoplay; gamepad" allowfullscreen
  style="width:100%;aspect-ratio:16/9;border:0;border-radius:12px"></iframe>
```

- **Use the code as it is.** The small PewPlay bar at the bottom of the game helps other people find us. Do not add the `sandbox` attribute to the iframe: the game will not start.
- **On phones, or for vertical games,** use `aspect-ratio:9/16` for a taller frame.
- **In WordPress** and other site builders, paste the code into a *Custom HTML* block. Some of them do not allow iframes, or put them in a protected frame where the game cannot start: in that case, link to the game page.

## Help PewPlay

- **Play and share:** send a game to a friend with the **Share** button on its page.
- **Embed a game** on your blog, school page or website.
- **Report a problem or suggest an idea** with the **Feedback** button on the game page, or from the [Contact page](https://www.pewplay.com/contact/).

More details in [How to help PewPlay](https://github.com/pewplay/.github/blob/main/CONTRIBUTING.md).

## Contact

- Website: [www.pewplay.com](https://www.pewplay.com/)
- Email: [contact@pewplay.com](mailto:contact@pewplay.com)
- Security: [how to report a problem privately](https://github.com/pewplay/.github/blob/main/SECURITY.md)
