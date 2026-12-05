+++
date = '{{ .Date }}'
draft = true
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
tags = []
# series = ['name']   # optional: groups this post into a series
# series_weight = 1    # optional: position in the series (default: by date)
+++
