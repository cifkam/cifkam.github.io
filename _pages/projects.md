---
layout: page
title: projects
permalink: /projects/
description:
nav: true
nav_order: 4
projects:
  - title: Camera tools
    url: /camera_tools/
    preview: camera_tools.png
    description: >-
      Interactive, browser-based visualizations of camera optics. Thin-lens tools show focus, depth of field and
      defocus blur, including lens tilt and the Scheimpflug rule, with calculators for depth of field and hyperfocal
      distance. Pinhole tools cover the projection model used in computer vision and the epipolar geometry of two
      cameras.
---

<!-- Reuses the publication list styling (.publications / ol.bibliography) so projects look like the papers list. -->
<div class="publications">
  <ol class="bibliography">
    {% for project in page.projects %}
      <li>
        <div class="row">
          <div class="col col-sm-4 abbr">
            {% if project.preview %}
              {% assign preview_path = project.preview | prepend: '/assets/img/project_preview/' %}
              <a href="{{ project.url }}">
                {% include figure.liquid loading="eager" path=preview_path sizes="400px" class="preview z-depth-1 rounded" alt=project.title %}
              </a>
            {% endif %}
          </div>
          <div class="col-sm-8">
            <div class="title"><a href="{{ project.url }}"><b>{{ project.title }}</b></a></div>
            <div class="periodical">{{ project.description }}</div>
          </div>
        </div>
      </li>
    {% endfor %}
  </ol>
</div>
