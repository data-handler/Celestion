# Celestion SL Series (moved)

The Celestion SL reference now lives at **https://www.audiomission.co.uk/celestion/**, and its
source (including `data/celestion.json`) is in
[data-handler/audio-mission](https://github.com/data-handler/audio-mission/tree/main/celestion),
history included. Please open issues and corrections there.

This repository only keeps `celestion.audiomission.co.uk` working for old links: `index.html`
and `404.html` redirect every old URL to the same path under `/celestion/`, keeping the
`#model` anchor, so links such as `celestion.audiomission.co.uk/#sl700` still open that model.
