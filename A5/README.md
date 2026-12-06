# Assignment 5 – Reflect

**Course:** 41934 Advanced BIM  
**Group:** 23 – Structures  
**Group members:** Inga, Sóley and Þórdís

---

## 1. Introduction

Throughout the Advanced BIM course, our group explored how OpenBIM can support structural engineering through information extraction, analysis, verification and collaboration.

Our initial focus was the structural capacity of existing steel columns. However, limitations in the available BIM information led us to redefine our use case and develop a semi-automated tool for consistency checking between structural reports and IFC models.

This assignment reflects on our collective work, individual learning experiences and the potential future applications of OpenBIM.

### Previous Assignments

| Assignment | Description |
| :--- | :--- |
| [A1 – Forensic BIM](../A1/README.md) | Investigation of the S206 steel columns in Building 2606. |
| [A2 – Use Case](../A2/README.md) | Definition of the use case, information requirements and BPMN workflows. |
| [A3 – Teach](../A3/README.md) | GitHub branches and pull requests for BIM collaboration. |
| [A4 – Tool](../A4/README.md) | Semi-automated comparison of structural reports and IFC models. |

---

## 2. Group Reflection

### 2.1 Did the Tool Address the Identified Use Case?

Our original use case focused on assessing the axial capacity of the S206 steel columns in Building 2606. However, these columns could not be identified in the available IFC model, which instead contained concrete columns.

We therefore redefined our use case and developed a Semi-Automated BIM–Report Consistency Checker using a structural report and IFC model from Building 308.

The tool addressed our revised use case by extracting and comparing structural information and identifying missing data and ambiguous matches. Of the 25 column records extracted from the structural report, 21 lacked sufficient dimensional information, while four had multiple possible IFC matches. No unique element matches could be confirmed.

Although the original structural capacity assessment was not completed, the revised tool demonstrated the importance of verifying the quality and completeness of BIM information before performing structural calculations.

As a group, we learned that automated BIM tools can support engineering assessments, but their effectiveness depends on the reliability and consistency of the available information. Manual verification and engineering judgement remain essential.

Further information about the tool and its results can be found in [A4 – Tool](../A4/README.md).

### 2.2 Application in Advanced Building Design

The developed tool is particularly relevant during the early design stages, when existing structural information is collected, reviewed and verified before detailed engineering assessments are performed.

By identifying missing information and potential inconsistencies between structural reports and IFC models, the tool can support structural engineers in establishing reliable input data for structural calculations and design decisions.

The tool could also be used during later design stages as a quality assurance measure to check the consistency of updated models and structural documentation.

**Relevant Advanced Building Design stage(s):** ( Stage A, B, C and/ or D) (skil ekki hvað hann vill hérna)

The tool is most relevant in Stage A, where existing building information is reviewed before further structural assessments. It could also be used in Stages B and C to check consistency between updated IFC models and structural documentation during design development.
---

---

## 3. Individual Reflection – Sóley

### 3.1 Learning Experience

Before starting this course, I had previous experience with BIM through my education in civil engineering and my professional experience in the construction industry. However, my experience was mainly focused on coordination, documentation and accessing project information rather than analysing the underlying BIM data.

At the beginning of the course, I would consider myself at the Modeller level. By the end of the course, I consider myself to have reached the Analyst level, with a better understanding of IFC data structures, information requirements and automated BIM workflows.

One of my most important learning outcomes was understanding that information available in BIM models is not necessarily complete or reliable. Our investigation demonstrated how missing information and inconsistent naming conventions can limit automated structural assessments.

I would like to further develop my Python and IfcOpenShell skills to become more independent in extracting, analysing and validating BIM information.

### 3.2 Process of Developing the Tutorial

Developing our tutorial on GitHub branches and pull requests improved my understanding of version control and structured collaboration. I learned how team members can work independently, review changes and contribute to a shared project in an organised way.

Although I do not currently see OpenBIM as a main focus of my master's thesis, the course has helped me develop useful skills in defining problems, identifying information requirements and evaluating the reliability of available data. These skills could be valuable in future research, regardless of the specific thesis topic.

I would not have preferred less freedom in choosing our use case, as it allowed us to explore a topic relevant to our interest in structural engineering. However, more guidance and practical examples at the beginning of the course would have been helpful.

I think the number of tools introduced during the course was appropriate. I would not remove any specific tools, but I would have appreciated more introductory exercises, particularly in Python and IfcOpenShell.

### 3.3 Future Use of OpenBIM

My main academic interest is structural engineering, and I currently see my master's thesis focusing more directly on this field rather than on OpenBIM. However, depending on the chosen topic, some of the tools and methods introduced in this course could still be useful.

I see greater potential for using OpenBIM in my professional career over the next ten years. Based on my previous experience in the construction industry, I recognise the importance of efficient information exchange, coordination and reliable project documentation.

I believe that automated data extraction and consistency checking could reduce manual work, improve collaboration between project stakeholders and support more reliable engineering decisions.
### 3.4 Wrap Up

Throughout A1–A5, I developed a broader understanding of BIM beyond modelling and coordination.

A1 and A2 taught me to critically evaluate available information and define structured engineering workflows. A3 improved my understanding of digital collaboration, while A4 demonstrated both the possibilities and limitations of automated BIM analysis. A5 allowed me to reflect on this learning process and identify areas for further development.

Overall, the course has provided me with a stronger foundation for using OpenBIM as a tool for structural engineering, information verification and decision-making.

---

## 4. Individual Reflection – Inga

### 4.1 Learning Experience

Before this course, I was familiar with BIM from summer job at a contractor, where the department I worked in used BIM models received from different designers. However, I did not work directly with BIM myself and had limited experience with it from my previous studies.

At the beginning of the course, I would consider myself at the Modeller level, and now I would say I am closer to the Analyst level. I have gained a better understanding of IFC data, Python and how BIM information can be extracted and compared. However, I still need more practice to use these tools independently.

### 4.2 Process of Developing the Tutorial

Developing the GitHub tutorial helped me understand branches, pull requests and how they can be used for collaboration. I also found this useful when working on our own tool.

I liked having some freedom to choose our use case, but at times it was difficult to know what was expected. More practical examples and guidance at the beginning would have been helpful, especially with Python. I think we were introduced to enough tools, and I would rather have spent more time understanding them than learning additional ones.

### 4.3 Future Use of OpenBIM

My main interests are structural engineering and building design, so I am not sure whether OpenBIM will be a central part of my master's thesis. However, I can see how it could be useful for accessing and checking structural information.

In my future career, I expect to encounter BIM models, particularly in projects involving designers, engineers and contractors. I also see potential in using automated tools to reduce manual work and identify inconsistencies.

### 4.4 Wrap Up

Throughout A1–A5, I gained a better understanding of what BIM can be used for beyond viewing models. The most challenging part was developing our tool, especially when we realised that our original approach would not work with the available data.

Overall, the course gave me a better understanding of OpenBIM and its limitations, although I still feel I need more hands-on experience to use the tools confidently.


---

## 5. Individual Reflection – Þórdís

### 5.1 Learning Experience

<!-- Describe your OpenBIM level at the beginning and end of the course, what you learned, what you still need to learn and how you might use OpenBIM in the future. -->

### 5.2 Process of Developing the Tutorial

<!-- Reflect on the tutorial development, potential thesis questions, whether you would have preferred less freedom in choosing the use case, and whether the number of tools was appropriate. Explain if you would add or remove any tools. -->

### 5.3 Future Use of OpenBIM

<!-- Discuss how you might use OpenBIM in your master's thesis and professional career over the next ten years. -->

### 5.4 Wrap Up

<!-- Summarise your individual learning journey through A1–A5. -->

---

## 6. Group Conclusion

The progression through A1–A5 demonstrated how OpenBIM can support structural engineering through structured workflows, digital collaboration and automated information processing.

Our project also highlighted that successful automation depends on the quality, completeness and consistency of the available information. Automated tools can support engineering decisions, but their results must be interpreted critically and verified when necessary.

Together, our [A3 tutorial](../A3/README.md), [A4 tool](../A4/README.md) and individual reflections in A5 demonstrate the development of our understanding and practical application of OpenBIM throughout the course.

---

*Prepared by Group 23 – Structures | DTU Advanced BIM*
