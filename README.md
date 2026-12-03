# SkillForge

## Contents

- [Team Members and Abstract](#team-members-and-abstract)
- [Project Description](#project-description)
- [User Stories and Design Diagrams](#user-stories-and-design-diagrams)
- [Project Tasks and Timeline](#project-tasks-and-timeline)
- [ABET Concerns Essay](#abet-concerns-essay)
- [PPT Slideshow](#ppt-slideshow)
- [Professional Biographies](#professional-biographies)
- [Budget](#budget)
- [Appendix](#appendix)

---

## Team Members and Abstract

- Noah Schumacher
- Ryan Broyles
- Manjinder Kaur
- Minh Nguyen
- Akshat Chaturvedi

**Advisor:** Professor Hawkins

**Project Abstract:** Project SkillForge is a platform integrating 3D-vision and robot learning technologies with a web interface for user-focused model development.  SkillForge operates on multi-hour video from multiple RGB-D camera angles of human movement and utilizes COLMAP + a marching cubes algorithm to curate 3D-mesh digital twins of the operating environment.  This will be ingested into a physics simulator to train a humanoid robot to imitate the human tool use in the digital twin.

## Project Description

Project SkillForge aims to develop a web-based platform that enables humanoid robots to learn tasks from human demonstration videos, reducing the need for manual robot demonstrations and extensive data labeling. The system processes video recordings captured from multiple RGB-D camera viewpoints to reconstruct the operating environment and extract relevant human actions.

The platform utilizes COLMAP and the marching cubes algorithm to generate 3D meshes of the physical environment, which are then integrated into a physics-based simulator for robot training. Through the web interface, users can upload demonstration videos, configure training parameters, review processed data, monitor training progress, and access generated models.

The primary goal of SkillForge is to make robotic skill acquisition more accessible, scalable, and cost-effective, particularly in industrial and manufacturing environments. By combining computer vision, 3D reconstruction, machine learning, and robotic simulation, the project seeks to reduce the time and resources required to train robots for real-world tasks.

## User Stories and Design Diagrams

- **US-01 Manufacturing VP:** Reduce costs and stay competitive through advanced robotics automation.
- **US-02 Robotics Engineer:** Automatically extract actions from demonstration videos instead of manually labeling each step.
- **US-03 ML-Ops Team Lead:** User Standard model formats so existing backend systems need no rewriting.
- **US-04 Robot Teleoperator:** Train from readily available third-person video, reducing manual robot demonstrations.
- **US-05 Robotics Engineer:** Allow flexible camera quality and viewpoints to support different training needs.

### High-Level Design

![Overall system architecture](Assets/high-level-design.png)

*[Overall architecture of system with four main components, external systems, and interfaces.]*

### Data model

![Data model](Assets/data-model.png)

*[Structure of how video uploading, processing, configuration, and training workflow will operate.]*

### Data Flow

![Flow for E1](Assets/data-flow-e1.png)

*[Flow for E1.]*

![Flow for E2](Assets/data-flow-e2.png)

*[Flow for E2.]*

![Flow for E3](Assets/data-flow-e3.png)

*[Flow for E3.]*

![Flow for E4](Assets/data-flow-e4.png)

*[Flow for E4.]*

![Flow for C1](Assets/data-flow-c1.png)

*[Flow for C1.]*

![Flow for C2](Assets/data-flow-c2.png)

*[Flow for C2.]*

## Project Tasks and Timeline

The SkillForge project is divided into 25 tasks across five development phases: architecture and foundations, application development, video perception and reconstruction, simulation and model training, and system integration and release. Tasks are distributed among five team members, with defined responsibilities, dependencies, and an estimated total effort of 528 hours.

Detailed Design: [https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/HW_Submissions/Design_Diagrams/D2/D2_Detailed_Design.pdf](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/HW_Submissions/Design_Diagrams/D2/D2_Detailed_Design.pdf)

![Project Gantt chart](Assets/project-gantt-chart.png)

The Gantt chart illustrates the planned task durations, assignments, dependencies, and seven major project milestones. It also incorporates contingency periods to accommodate potential technical challenges and development delays. This timeline provides a structured roadmap for monitoring progress and delivering an integrated SkillForge prototype.

## ABET Concerns Essay

Project SkillForge has a few major constraints that are to be taken into consideration. For economic constraints, limited funding restricts computing resources, GPU usage, and data storage, requiring training videos to remain under 25GB and neural networks to use no more than 24GB of VRAM. The team will also take advantage of Modal AI’s credits that are given monthly for free. For professional constraints, limited experience in robotics and neural network research means the team will focus on areas within its expertise, such as frontend development, backend infrastructure, and website design. This will be done with guidance from advisors and professors. For security constraints, the project must protect customer payment information and video data by avoiding the storage of payment details and deleting uploaded videos after use. During the initial development stage, the team will prioritize affordable computing resources while maintaining deployment flexibility through tools such as docker.

**Link →** [HW_Submissions/Constraints_Essay.md](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/HW_Submissions/Constraints_Essay.md)

## PPT Slideshow

**Link →** [presentation_powerpoint.pptx](https://mailuc-my.sharepoint.com/:p:/r/personal/schumanc_mail_uc_edu/Documents/CompSci/Fall2026/SeniorDesignSem1/Group-SkillForge/Project-Presentation/presentation_powerpoint.pptx?d=w6bc366cc7cd547658852d57d59799dec&csf=1&web=1&e=aQYTvh)

## Professional Biographies

- Noah Schumacher - > [professional_bios/ProfessionalBiographyNoahSchumacher.md](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/professional_bios/ProfessionalBiographyNoahSchumacher.md)
- Ryan Broyles - >  [professional_bios/Professional Biography Ryan Broyles.md](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/professional_bios/Professional%20Biography%20Ryan%20Broyles.md)
- Manjinder Kaur - > [professional_bios/Professional-Biography-ManjinderKaur.md](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/professional_bios/Professional-Biography-ManjinderKaur.md)
- Minh Nguyen -> [professional_bios/ProfessionalBiographyMinhNguyen.md](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/professional_bios/Minh%20Nguyen_%20Professional%20Biography.md)
- Akshat Chaturvedi -> [professional_bios/ProfessionalBiographyAkshat.md](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/professional_bios/ProfessionalBiography-Akshat.md)

## Budget

As of the last update to this notebook (12/2/2026), no expenses have been made on this project.

## Appendix

### References

- [fVDB](https://github.com/openvdb/fvdb-core) → GPU-accelerated 3D reconstruction and sparse volumetric data processing.
- [COLMAP](https://colmap.github.io/) → Structure-from-Motion (SfM), camera pose estimation, and initial point cloud reconstruction.
- [InterCap Dataset](https://intercap.is.tue.mpg.de/) → Multi-view RGB-D recordings of human-object interactions for development and evaluation.
- [Object-centric 3D Motion Field for Robot Learning from Human Videos](https://zhaohengyin.github.io/3DMF/) → Research foundation for extracting transferable robotic skills from human demonstrations.
- [RoboGSim](https://robogsim.github.io/) → Research inspiration for Gaussian Splatting-based Real2Sim2Real robotic simulation.
- [3D Gaussian Splatting (3DGS)](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/) → Foundational methodology for high-fidelity 3D scene reconstruction and rendering.
- [Open3D](https://www.open3d.org/) → Point cloud processing, RGB-D fusion, and triangle mesh reconstruction.
- [MuJoCo](https://mujoco.org/) → Physics-based robotic simulation and policy evaluation.


#### Meeting Notes

meeting notes: [Meeting_Notes](https://github.com/uc-cs5001-teamproject/SkillForge/tree/main/Meeting_Notes)

### evidence of 45 hours of effort per member

- Noah Schumacher: [Design_Notebooks/schumacher_notebook.pdf](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/Design_Notebooks/schumacher_notebook.pdf)
- Ryan Broyles: [Design_Notebooks/Broyles_notebook.pdf](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/Design_Notebooks/broyles_notebook.pdf)
- Manjinder Kaur: [Design_Notebooks/kaur_notebook.pdf](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/Design_Notebooks/kaur_notebook.pdf)
- Minh Nguyen: [Design_Notebooks/Minh_notebook.pdf](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/Design_Notebooks/minh_notebook.pdf)
- Akshat Chaturvedi: [Design_Notebooks/Akshat.pdf](https://github.com/uc-cs5001-teamproject/SkillForge/blob/main/Design_Notebooks/Akshat_Notebook.pdf)
