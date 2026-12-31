---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date | time.Format "2006-01-02" }}
description: ""   # one sentence, for listings and link previews
topic:            # one key from content/topics/_index.md
tags: []          # two to four
# series: ["Name of the series"]
# series_order: 1
featured: false   # true puts it on the home page
draft: true
---
