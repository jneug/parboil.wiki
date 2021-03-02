# How to create templates

Project templates are folders with a simple structure:

```
blog-article
    template
        {% time '%Y-%m-%d' %}_{{ Title|sluggify }}.md
    project.json
```

