<div class="publication-list">
{% for link in site.data.publications.main %}
<article class="publication">
  {% if link.poster %}
  <a class="publication-poster" href="{{ link.poster | relative_url }}"><img src="{{ link.poster | relative_url }}" alt="Research poster for {{ link.title | strip_html | escape }}" loading="lazy"></a>
  {% endif %}
  <div class="publication-body">
    <h3>{% if link.permalink %}<a href="{{ link.permalink }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</h3>
    <p class="authors">{{ link.authors }}</p>
    <p class="journal"><em>{{ link.conference }}</em></p>
    <div class="publication-links">
      {% if link.pdf %}<a href="{{ link.pdf }}">PDF</a>{% endif %}
      {% if link.permalink %}<a href="{{ link.permalink }}">DOI</a>{% endif %}
      {% if link.bibtex %}<a href="{{ link.bibtex | relative_url }}">Citation</a>{% endif %}
      {% if link.poster %}<a href="{{ link.poster | relative_url }}">Poster</a>{% endif %}
      {% if link.code %}<a href="{{ link.code }}">Code</a>{% endif %}
      {% if link.page %}<a href="{{ link.page }}">Project page</a>{% endif %}
      {% if link.notes %}<span>{{ link.notes }}</span>{% endif %}
      {% if link.others %}{{ link.others }}{% endif %}
    </div>
  </div>
</article>
{% endfor %}
</div>
