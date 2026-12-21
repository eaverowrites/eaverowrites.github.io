---
layout: about
title: Eric Vero, PhD
permalink: /
subtitle: Research Consultant | Web Archiving | Disability & Inclusion | Internet Archive Guide
social: true

profile:
  align: right
  image: profile-pic-1.jpeg
  image_circular: true
  show_social_links: true
  more_info: >
    <p>eavero@uwaterloo.ca // Woodstock, ON</p>

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: true
  scrollable: true
  limit: 3
---

Dr. Eric Vero is a SSHRC Doctoral Fellow (2020-2024) studying disability and fandom through a digital lens. He publishes non-fiction about the Mad and queer experience under the name E. A. Vero. His dissertation, ([Freaking Fans: An Oral History of Disability in Fan Spaces](https://uwspace.uwaterloo.ca/items/20200081-69ba-4a2e-9e3b-78ae0e988880/)), explored how disabled fans fight ableism through sharing and shaping stories. It is currently a book project under peer review with McGill-Queen's University Press. 

***

## Latest from the blog

{% for post in site.posts limit:3 %}
### [{{ post.title }}]({{ post.url | relative_url }})
*{{ post.date | date: "%B %-d, %Y" }}*

{{ post.description }}
{% endfor %}

[See all posts](/blog/)

***

ORCID: <https://orcid.org/0009-0009-9497-153X> |
Instagram: [@eaverowrites](https://www.instagram.com/eaverowrites/) |
Zotero: [eavero7](https://www.zotero.org/eavero7/library) |
Email: <eavero@uwaterloo.ca> 
