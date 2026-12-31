---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date | time.Format "2006-01-02" }}
description: ""
topic:            # one key from content/topics/_index.md
tags: []          # two to four
draft: true
---
