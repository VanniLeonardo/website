---
title: "Experience"
description: "Experience of Leonardo Vanni. Computer vision research at BMW Group, open-source contributions to Kornia, medical 3D vision, real-time perception for a prosthetic arm, and machine learning engineering at Accenture."
# Roles, newest first. Every bullet must be supported by the current CV.
# `featured` entries also appear, without bullets, on the homepage.
entries:
  - role: "Computer Vision Researcher (Working Student), End-to-End Autonomous Driving"
    organization: "BMW Group"
    period: "November 2026 – present"
    featured: true
  - role: "Open-Source Contributor"
    organization: "Kornia"
    period: "June 2026 – present"
    featured: true
    bullets:
      - "Fixed geometric-convention bugs across the library: pixel normalization in 2D image warps, the sampling-grid axis order in 3D warps, and SOLD2 descriptor sampling relative to the reference implementation."
      - "Made the five-point essential-matrix solver robust and differentiable, fixing a regression that broke about half of all minimal samples, crashes on degenerate inputs, and missing gradients for fewer than nine correspondences."
      - "Added stereo evaluation metrics (MAE, RMSE, bad-pixel, KITTI D1), with tests and documentation."
    links:
      - label: "Merged pull requests"
        url: "https://github.com/kornia/kornia/pulls?q=is%3Apr+author%3AVanniLeonardo+is%3Amerged"
  - role: "Computer Vision Researcher"
    organization: "Vision Dental"
    period: "June 2025 – September 2025"
    featured: true
    bullets:
      - "Built a GPU-accelerated CT reconstruction and 3D U-Net pipeline that segments and classifies scans, producing reports at the level of individual teeth and lesions."
      - "Added ensemble-based voxel uncertainty, temperature calibration, and abstention on high-risk predictions when confidence is low."
  - role: "Computer Vision Lead, Intelligent Prosthetic Arm"
    organization: "Politecnico di Milano & Bocconi AI and Neuroscience Association"
    period: "September 2024 – June 2025"
    featured: true
    bullets:
      - "Led 3D scene perception for an EEG-controlled prosthetic arm, combining object detection, monocular depth, segmentation, hand tracking, and Kalman-filtered state estimation."
      - "Implemented real-time grasp validation from object geometry and hand pose, with a graphical demonstrator and a containerized deployment."
    links:
      - label: "Code (GitHub)"
        url: "https://github.com/VanniLeonardo/Prosthetic-Arm"
      - label: "Report (ResearchGate)"
        url: "https://www.researchgate.net/publication/393399982_Vision-Based_Grasp_Validation_for_Prosthetic_Arms_using_3D_Scene_Analysis"
  - role: "Machine Learning Engineer, Data and AI"
    organization: "Accenture"
    period: "June 2025 – September 2025"
    featured: true
    bullets:
      - "Built a BERT and medical-LLM pipeline mapping diagnoses to a 20,000-class medical ontology with 94% accuracy."
      - "Increased OCR and OpenCV document throughput from 2 to 15 documents per minute, a 7.5 times improvement."
# Compact teaching and leadership block, shown below the roles.
teaching:
  - role: "Teaching Assistant, Mathematical Analysis II"
    organization: "Bocconi University"
    period: "January 2025 – July 2026"
    note: "Selected by faculty to design and deliver three lectures on multivariable analysis and optimization."
  - role: "AI Tutor Developer, Advanced Analysis and Optimization I"
    organization: "Bocconi University"
    period: "January 2025 – July 2026"
    note: "Developed the official course tutor for personalized guidance on ODE theory."
  - role: "Guest Speaker"
    organization: "Bocconi Summer School"
    period: "2025"
    note: "Delivered a computer-vision lecture and practical workshop."
  - role: "Head of Research"
    organization: "Bocconi AI and Neuroscience Association"
    period: "October 2023 – July 2026"
    note: "Coordinated and mentored 60 student researchers, defining ML projects with faculty and external research partners. The association was featured by Forbes Next Leaders (Forbes Italia) as a student-run AI research lab."
  - role: "Cofounder"
    organization: "Bocconi Association for Mathematical Sciences"
    period: "July 2025 – July 2026"
    note: "Established a faculty-mentored training program for the Imperial–Cambridge Mathematics Competition; placed 45th of 680 in round one and qualified for round two."
---

Research and engineering roles across autonomous driving, open source,
medical imaging, robotics perception, and applied machine learning.
