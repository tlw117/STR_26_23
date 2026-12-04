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

### 2.1 Summary of Peer Feedback

[Insert a summary of the peer feedback received on our A3 tutorial, including its strengths, suggested improvements and what we learned from the feedback.]

Our tutorial focused on GitHub branches and pull requests to demonstrate how team members can work independently, review changes and contribute to a shared BIM project.

The tutorial is available as both written instructions and a practical video demonstration:

- [Written Tutorial – A3](../A3/README.md)
- [Video Tutorial](https://www.youtube.com/watch?v=ZSNLMRQG7_U)

### 2.2 Evaluation of the Developed Tool

Our original use case focused on assessing the axial capacity of the S206 steel columns in Building 2606. However, these columns could not be identified in the available IFC model, which instead contained concrete columns.

This led us to redefine our use case and develop a Semi-Automated BIM–Report Consistency Checker using a structural report and IFC model from Building 308.

The tool was developed using Python, IfcOpenShell and PyMuPDF. It extracts column information, compares available identifiers, materials and dimensions, and highlights missing information and ambiguous matches.

The tool processed 25 column records from the structural report and 211 columns from the IFC model. Of the 25 report records, 21 lacked sufficient dimensional information, while four had multiple possible IFC matches. No unique element matches could be confirmed.

Although the tool does not directly address the original structural capacity calculation, it addresses the revised use case by identifying information that requires further engineering review. Both controlled comparison tests were successful.

The development process demonstrated the importance of consistent identifiers, complete information and manual verification when using BIM data for engineering purposes.

Future improvements could include location-based matching, information extraction from structural drawings and IDS validation.

Further information about the implementation, results and limitations can be found in [A4 – Tool](../A4/README.md).

### 2.3 Application in Advanced Building Design

The developed tool is primarily relevant during the design phase, when existing structural information must be reviewed and verified before engineering assessments and design decisions are made.

It can support structural engineers by identifying missing information and potential inconsistencies before performing detailed structural calculations.

**Relevant Advanced Building Design stage(s):** [Insert Stage A, B, C and/or D and explain why.]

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

<!-- Describe your OpenBIM level at the beginning and end of the course, what you learned, what you still need to learn and how you might use OpenBIM in the future. -->

### 4.2 Process of Developing the Tutorial

<!-- Reflect on the tutorial development, potential thesis questions, whether you would have preferred less freedom in choosing the use case, and whether the number of tools was appropriate. Explain if you would add or remove any tools. -->

### 4.3 Future Use of OpenBIM

<!-- Discuss how you might use OpenBIM in your master's thesis and professional career over the next ten years. -->

### 4.4 Wrap Up

<!-- Summarise your individual learning journey through A1–A5. -->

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
