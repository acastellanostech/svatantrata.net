---
layout: default
title: Home
---
<div class="strip"><div class="wrapper">
<h1>Alexander Castellanos</h1>
<p>I build hardware, and I run the systems around it. I'm a first-year student at UW–Madison working toward computer engineering. I designed a RISC-V processor that runs on an FPGA, and I brought a six-node server cluster at home back to life.</p>
</div></div>
<div class="wrapper body">

<figure>
<img src="{{ '/assets/img/rv32i/board.jpg' | relative_url }}" width="1600" height="851" alt="Tang Nano 20K FPGA board on a breadboard with three of its six orange LEDs lit">
<figcaption>My own processor counting button presses in binary. The LEDs show 19. <a href="{{ '/projects/rv32i/' | relative_url }}">See how it works and what is tested so far</a>.</figcaption>
</figure>

<h2>Projects</h2>
{% include project_rows.html %}

<h2>Background</h2>
<table><tbody>
<tr><th scope="row">Studying</th><td>UW–Madison, since fall 2026. Applying to Computer Engineering in spring 2027.</td></tr>
<tr><th scope="row">Degree</th><td>Associate degree in IT support, Blackhawk Technical College, finished during high school (May 2026)</td></tr>
<tr><th scope="row">Working</th><td>Technical staff at UW–Madison's Grainger Design Innovation Lab, supervising students on shop machines and closing up at night</td></tr>
<tr><th scope="row">Before that</th><td>Undergraduate researcher at UW–Madison (summer 2026), IT infrastructure intern at Blackhawk Technical College (summer 2025)</td></tr>
<tr><th scope="row">Contact</th><td><a href="{{ '/resume/' | relative_url }}">Resume and email</a>, <a href="https://github.com/{{ site.github_username }}">GitHub</a></td></tr>
</tbody></table>

<h2>Latest posts</h2>
<ul class="posts">
{% for post in site.posts limit:3 %}<li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time></li>
{% endfor %}</ul>
</div>
