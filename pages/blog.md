---
layout: page
permalink: /blog/
title: Blog
description: Notes on web archiving and digital history
---

{% for post in site.posts %}
### [{{ post.title }}]({{ post.url | relative_url }})
{{ post.date | date: "%B %-d, %Y" }}

{{ post.description }}
{% endfor %}
