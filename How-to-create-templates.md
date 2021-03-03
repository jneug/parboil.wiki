# How to create templates

Project templates are folders with a simple structure:

```
blog-article
    template
        {% time '%Y-%m-%d' %}_{{ Title|sluggify }}.md
    project.json
```

This defines a template named `blog-article` that creates a file named with the current date and the sluggified title for the blog post (`2021-03-03_how-to-write-a-template.md`). The content of `{% time '%Y-%m-%d' %}_{{ Title|sluggify }}.md` might look like this:

```
---
title:{{ Title|titlecase }}
date:{% time '%c' %}
---

# {{ Title|titlecase }}


```

`{{ Title }}` and `{% time %}` are special tags that get replaced with other values when the template is used.

`project.json`might look like this:

```
{
    "fields": {
        "Title": ""
    }
}
```

This lets **parboil** know, that the user should enter a title when the template is used. The value entered by the user is then parsed into the `.md` file above.