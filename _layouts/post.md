---
layout: default
---
        <h2>{{page.title}}</h1>
        <h3>{{page.date | date_to_string}}</h3>
        <h3>{{page.subtitle}}</h3>

        <div class="prev-next">
        {% if page.previous.url %}
          <a class="button" href="{{site.baseurl}}{{page.previous.url}}">&laquo;prev</a>
        {% endif %}
        {% if page.next.url %}
          <a class="button" href="{{site.baseurl}}{{page.next.url}}">next&raquo;</a>
        {% endif %}
        </div>

        <div class="scope"></div>
{{ content }}

        <div class="prev-next">
        {% if page.previous.url %}
          <a class="button" href="{{site.baseurl}}{{page.previous.url}}">&laquo;prev</a>
        {% endif %}
        {% if page.next.url %}
          <a class="button" href="{{site.baseurl}}{{page.next.url}}">next&raquo;</a>
        {% endif %}
        </div>
  <!--

  {% for post in site.confusion-breeds-clarity%}
  <article class="chapter-preview {% if post.url == page.url %} chapter-underline {% endif %}">
        <p>

        <a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a>
        <i>{{ post.subtitle }}</i>
        </p>

    </article>
  {% endfor %}
  -->
</div>
