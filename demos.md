---
title: Demos
description: A list of demos
layout: list
---

# Demos

{% assign demo_files = site.static_files | where_exp: "file", "file.path contains 'demos/'" | where_exp: "file", "file.extname == '.html'" | sort: "path" %}
{% for demo in demo_files %}
- [{{ demo.name }}]({{ demo.path | prepend: "/" | relative_url }})
{% endfor %}
