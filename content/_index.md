
---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

design:
  spacing: '5rem'

sections:
  # --------------------------------------------------
  # Biography and academic profile
  # --------------------------------------------------
  - block: resume-biography-3
    content:
      username: me
      text: ''
      button:
        text: Download Academic CV
        url: uploads/resume.pdf
      headings:
        about: About
        education: Education
        interests: Research Interests
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  # --------------------------------------------------
  # Research overview
  # --------------------------------------------------
  - block: markdown
    content:
      title: 'Research Overview'
      subtitle: 'Artificial Intelligence, Biomedical Data Science and Analytical Chemistry'
      text: |-
        My research focuses on developing and applying machine learning and artificial intelligence methods to complex problems in healthcare and the natural sciences. I work across biomedical imaging, bioinformatics and analytical chemistry, with a particular interest in using data-driven approaches to better understand biological processes and support scientific discovery.

        My background includes medical image analysis, computer vision, deep learning and biomedical data science. During my previous research at Fondazione Ri.MED and the University of Houston, I worked on medical imaging, MRI and PET data, image preprocessing, predictive modelling and AI-based approaches for biomedical applications.

        I am currently a Research Fellow at the University of Plymouth, where my work focuses on data science and analytical chemistry. I investigate breathomics and volatile organic compounds (VOCs), using statistical analysis and machine learning to study complex chemical profiles, identify potential biomarkers and explore patterns associated with different health conditions. This work involves high-dimensional data analysis, feature selection, classification and reproducible computational methods.

        Across these areas, I am particularly interested in developing reliable, interpretable and transferable AI methods that can address real-world research challenges. I also enjoy working with researchers from different disciplines and contributing to collaborative projects that bring together mathematics, computing, biomedical science and analytical chemistry.

        I welcome opportunities for research collaboration, academic exchange and interdisciplinary projects.
    design:
      columns: '1'
      css_class: 'text-justify'

  # --------------------------------------------------
  # Research interests
  # --------------------------------------------------
  - block: markdown
    content:
      title: 'Research Interests'
      text: |-
        My main research interests include:

        - Artificial intelligence and machine learning
        - Deep learning, computer vision and generative models
        - Biomedical imaging and medical image analysis
        - Bioinformatics and multimodal biomedical data science
        - Breathomics, VOC profiling and analytical chemistry
        - Statistical learning and high-dimensional data analysis
        - Feature selection, biomarker discovery and predictive modelling
        - Explainable AI and interpretable machine learning
        - Foundation models and AI for scientific discovery
    design:
      columns: '1'

  # --------------------------------------------------
  # Featured publications
  # --------------------------------------------------
  - block: collection
    id: papers
    content:
      title: Featured Publications
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2

  # --------------------------------------------------
  # Recent publications
  # --------------------------------------------------
  - block: collection
    content:
      title: Recent Publications
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation

  # --------------------------------------------------
  # Academic talks and presentations
  # --------------------------------------------------
  - block: collection
    id: talks
    content:
      title: Conferences and Presentations
      filters:
        folders:
          - events
    design:
      view: card

  # --------------------------------------------------
  # Research news and updates
  # --------------------------------------------------
  - block: collection
    id: news
    content:
      title: Research News and Updates
      page_type: blog
      count: 6
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: true
        exclude_past: false
        publication_type: ''
      offset: 0
      order: desc
    design:
      view: card
      spacing:
        padding: [0, 0, 0, 0]
---
