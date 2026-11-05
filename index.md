---
title: Apps
description: A list of apps
layout: list
---

# Apps

These apps were developed by [Analythium](https://a8m.io)

## Embedded Apps

{% assign redirects = site.pages | where_exp: "item", "item.embed_url != nil" %}
| Title      | Description | Embed URL    | Original URL    |
|------------|-------------|--------------|-----------------|
{% for page in redirects %}| {{ page.title | escape }} | _{{ page.description | escape }}_ | [`{{ page.url }}`]({{ page.url | relative_url }}) | <{{ page.embed_url }}> |
{% endfor %}

## Other Apps (not embedded)

- Western Boreal Initiative, full extent: <https://wbi.predictiveecology.org/apps/wbi/>
- Western Boreal Initiative, Northwest Territories: <https://wbi.predictiveecology.org/apps/nwt/>
- COVID dashboard, JavaScript & data API: <https://hub.analythium.io/covidapp/>

## Demos

Visit the [demos](demos/) page.

## Instructions

### Adding demo through the GitHub web interface

1. On your computer, put the HTML file inside a folder called `demos`, you can add multiple HTML files to this folder.
2. Navigate to the repository on GitHub: <https://github.com/analythium/apps>, log in if necessary to gain write access.
3. Click on the "Add file" button and select "Upload files" to add a demo.
4. Drag the `demos` folder containing your HTML file into the upload area on GitHub, this will upload the folder and its contents and you will see them listed for confirmation, e.g. `/demos/demo-file-name.html`, etc.
5. Click on the "Commit changes" button to upload the files to the repository.

### Updating through the command line

Prerequisites:

- Git installed on your system
- Access to the repository with write permissions

Check out the repository by running:

```bash
git clone https://github.com/analythium/apps.git
```

Now open the repository in your preferred code editor.

How to add a new app to this list:

1. Create a new page in the repository with the app details.
2. Include the `embed_url` in the front matter if the app should be embedded.
3. Add the app to the appropriate section (Embedded Apps or Other Apps) in this list.
4. Commit and push your changes (`git commit -m "Add new app" && git push`).
5. The new app should now appear in the appropriate section on this page.

For examples:

```yaml
---
title: Title
description: Description of the app
embed_url: https://example.com/embed-url/
---
```

How to add a self-contained HTML demo:

1. Create a new HTML file.
2. Add your HTML content to the `demo` folder.
3. Commit and push your changes (`git commit -m "Add new demo" && git push`).
4. The new demo should now be accessible from the [demos](demos/) page.

Lastly, refresh the page and check if the new app or demo shows up correctly.
