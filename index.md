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
    <p>eavero@uwaterloo.ca</p>

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: true
  scrollable: true
  limit: 3
---

Dr. Eric Vero is a historian and research consultant specializing in web archiving and digital research projects. His research focuses on how marginalized communities preserve and share their stories online. His SSHRC-funded dissertation, [Freaking Fans: An Oral History of Disability in Fan Spaces](https://uwspace.uwaterloo.ca/items/20200081-69ba-4a2e-9e3b-78ae0e988880/), explored how disabled fans fight ableism through sharing and shaping stories. It is currently a book project under peer review with McGill-Queen's University Press. He also publishes literary non-fiction under the pen name E. A. Vero.

I offer consultation services for universities, non-profits, and community organizations. I specialize in building web archive collections, archiving social media and organizational websites, navigating [archive.org](https://archive.org) material, and providing best practices for accessibility in digital research. For an example of my work, [see the introduction]([https://eaverowrites.com/blog/](https://eaverowrites.com/2026/12/21/intro.html)) for my 21,000 page web archive detailing mental health resources and news during the Covid-19 pandemic. 

Feel free to send inquiry emails to <eavero@uwaterloo.ca>.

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
