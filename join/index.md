---
title: Join Us
nav:
  order: 7
  tooltip: Positions, thesis projects, and contact
redirect_from: /contact/
---

# {% include icon.html icon="fa-solid fa-user-plus" %}Join Us

We are always looking for motivated students, researchers, and industrial collaborators who want to work at the intersection of extended reality, AI, simulation, and industrial innovation.

{% include section.html %}

## Positions

### Postdoc in industrial energy flexibility (FLEXIVA)

**Applications closed** · Selection in progress · Ref. UFV-PA 2026/3382

The call for a postdoctoral researcher in industrial energy flexibility within the [FLEXIVA]({{ "projects/flexiva" | relative_url }}) project closed on 27 November 2026, and the selection process is now under way.
Thank you to everyone who applied. Applicants will be contacted through Uppsala University's recruitment system.

{% include section.html %}

## Upcoming positions

### PhD position

<!-- TODO: add the topic and expected opening when known -->
A fully funded PhD position at XRIA Lab will be announced soon.

{%
  include button.html
  type="email"
  text="Express interest"
  link="kaveh.amouzgar@angstrom.uu.se?subject=PhD%20position%20-%20XRIA%20Lab"
%}

{% include section.html %}

## Master's thesis projects

We supervise Master's theses in industrial engineering, XR, AI, simulation, and optimization, often connected to our research projects and industrial partners.

{% assign open_theses = site.data.theses | where: "status", "open" %}
{% assign filled_theses = site.data.theses | where: "status", "filled" %}
{% assign main_theses = open_theses | where_exp: "t", "t.area == nil" %}
{% assign sports_theses = open_theses | where: "area", "sports" %}

{% if open_theses.size > 0 %}
The topics below are currently open. Click a topic to read the full description; please contact the person listed for each topic.

{% for thesis in main_theses %}
  {% include thesis.html thesis=thesis %}
{% endfor %}

{% if sports_theses.size > 0 %}
### Sports analytics

The optimization, reinforcement learning, and explainable AI methods we use in manufacturing also apply to professional football.
These topics are led by [Pegah Rahimian]({{ "members/pegah-rahimian" | relative_url }}).

{% for thesis in sports_theses %}
  {% include thesis.html thesis=thesis %}
{% endfor %}
{% endif %}
{% else %}
All our current thesis topics have been filled. New topics will be posted here.
{% endif %}

{% if filled_theses.size > 0 %}
### Filled topics

These topics have been taken by students and are no longer available. Click a topic to read what the students are working on.

{% for thesis in filled_theses %}
  {% include thesis.html thesis=thesis %}
{% endfor %}
{% endif %}

Have your own idea within our research areas? Contact **Kaveh Amouzgar** to discuss it.

<script>
  // open a thesis card when the page is visited with its link, e.g. /join/#its-title
  (function () {
    var el = location.hash && document.getElementById(decodeURIComponent(location.hash.slice(1)));
    if (el && el.tagName === "DETAILS") { el.open = true; el.scrollIntoView(); }
  })();
</script>

## Internships

We welcome students interested in applying XR and AI to real-world industrial challenges.

{% include section.html %}

## Contact

For collaboration, student projects, or open positions, contact **Kaveh Amouzgar**, Lab Director.

{%
  include button.html
  type="email"
  text="kaveh.amouzgar@angstrom.uu.se"
  link="kaveh.amouzgar@angstrom.uu.se"
%}
{%
  include button.html
  type="address"
  text="Uppsala University, Sweden"
  link="https://www.uu.se/en"
%}
