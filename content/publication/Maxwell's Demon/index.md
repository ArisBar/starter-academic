---
title: "Maxwell's Demon at Work: Efficient Pruning by Leveraging Saturation of Neurons"
authors: [S. Dufort-Labbé, P. D'Oro, E. Nikishin, R. Pascanu, P. Bacon, A. Baratin]
date: "2025-01-01T00:00:00Z"
doi: ""

# Schedule page publish date (NOT publication's date).
publishDate: "2025-01-01T00:00:00Z"

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["2"]

# Publication name and optional abbreviated publication name.
publication: "TMLR, 2025"
publication_short: "TMLR, 2025"

abstract: "When training neural networks, dying neurons -- units becoming inactive or saturated -- are traditionally seen as harmful. This paper sheds new light on this phenomenon. By exploring the impact of various hyperparameter configurations on dying neurons during training, we gather insights on how to improve upon sparse training approaches to pruning. We introduce Demon Pruning (DemP), a method that controls the proliferation of dead neurons through a combination of noise injection on active units and a one-cycle schedule regularization strategy, dynamically leading to network sparsity. Experiments on CIFAR-10 and ImageNet datasets demonstrate that DemP outperforms existing dense-to-sparse structured pruning methods, achieving better accuracy-sparsity tradeoffs and accelerating training by up to 3.56$\\times$. These findings provide a novel perspective on dying neurons as a resource for efficient model compression and optimization."

# Summary. An optional shortened abstract.
summary: "TMLR, 2025"

categories:
- Machine Learning

tags:
- Peer-reviewed
featured: false

links:
- name: arXiv
  url: https://arxiv.org/abs/2403.07688
  icon_pack: fab

url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: ''
  focal_point: ""
  preview_only: false

projects: []
slides: ""
---
