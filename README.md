<h3 align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/logos/exports/1544x1544_circle.png" width="100" alt="Logo"/><br/>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
	Catppuccin for <a href="https://ableton.com">Ableton Live</a>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
</h3>

<p align="center">
	<a href="https://github.com/sliipkat/ableton-live/stargazers"><img src="https://img.shields.io/github/stars/sliipkat/ableton-live?colorA=363a4f&colorB=b7bdf8&style=for-the-badge"></a>
	<a href="https://github.com/sliipkat/ableton-live/issues"><img src="https://img.shields.io/github/issues/sliipkat/ableton-live?colorA=363a4f&colorB=f5a97f&style=for-the-badge"></a>
	<a href="https://github.com/sliipkat/ableton-live/contributors"><img src="https://img.shields.io/github/contributors/sliipkat/ableton-live?colorA=363a4f&colorB=a6da95&style=for-the-badge"></a>
</p>

<p align="center">
	<img src="assets/preview.webp"/>
</p>

## Previews

<details>
<summary>🌻 Latte</summary>
<img src="assets/latte.webp"/>
</details>
<details>
<summary>🪴 Frappé</summary>
<img src="assets/frappe.webp"/>
</details>
<details>
<summary>🌺 Macchiato</summary>
<img src="assets/macchiato.webp"/>
</details>
<details>
<summary>🌿 Mocha</summary>
<img src="assets/mocha.webp"/>
</details>

## Usage

1. Go to the [`/themes`](./themes) folder and download the `.ask` file for your preferred flavor.
2. Move the file to the Ableton themes folder:

	Windows: **C:\ProgramData\Ableton\[Your Live Version]\Resources\Themes**

	macOS: **/Applications/Ableton Live [Your Version].app/Contents/App-Resources/Themes**

3. Open Ableton Live and go to:
	**Options** > **Settings** > **Themes & Colors**
4. Select the desired flavor from the **Theme** dropdown.

## Development

The `.ask` files in [`themes`](./themes) are generated with [Whiskers](https://github.com/catppuccin/whiskers) from [`ableton-live.ask.tera`](./ableton-live.ask.tera). Edit the template, not the generated files:

```console
whiskers ableton-live.ask.tera
```

## Additional Info

This theme was built and tested primarily on **Ableton Live 12**.  

It may not be fully compatible with earlier versions.

Track color accents in Ableton Live are not fully themeable via the standard `.ask` format. I'm looking for ways to make them visually consistent in future updates.

## 💝 Thanks to

- [sliipkat](https://github.com/sliipkat)

&nbsp;

<p align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/footers/gray0_ctp_on_line.svg?sanitize=true" />
</p>

<p align="center">
	Copyright &copy; 2021-present <a href="https://github.com/catppuccin" target="_blank">Catppuccin Org</a>
</p>

<p align="center">
	<a href="https://github.com/catppuccin/catppuccin/blob/main/LICENSE"><img src="https://img.shields.io/static/v1.svg?style=for-the-badge&label=License&message=MIT&logoColor=d9e0ee&colorA=363a4f&colorB=b7bdf8"/></a>
</p>
