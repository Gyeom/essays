---
title: ""
slug: "{{ replaceRE `^\d{4}-\d{2}-\d{2}-` "" .File.ContentBaseName }}"
date: {{ .Date | time.Format "2006-01-02" }}
draft: true
summary: ""
---
