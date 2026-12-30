---
title : "Know More <br> About Me"
image : "images/backgrounds/portrait.jpg"
# button
button:
  enable : true
  label : "View my CV"
  link : "https://github.com/juliennyambal/CV/raw/master/Julien%20Nyambal%20CV.pdf"

########################### Achievements ############################
achievements:
  enable : true
  title : "Selected Achievements"
  achievement_list:
    # achievement item loop
    - name : "MTN Group"
      content : "Defined the reference architecture and led a five-person team to launch the Decision Management Framework AI Assistant for MTN Group executives, built on retrieval-augmented generation (RAG), pgvector and Azure OpenAI."
    - name : "MTN Group FinTech"
      content : "Design and run a lakehouse data platform integrating six source systems and over 3 million new records daily across multiple African markets, with data quality and reconciliation controls."
    - name : "Capitec Bank"
      content : "Architected the migration of machine learning infrastructure to the cloud, reducing operational costs by approximately 70%, with MLOps and governance controls for production models."
    - name : "Standard Bank CIB"
      content : "Designed and delivered an AI-powered foreign exchange recommendation solution that contributed over $300,000 in revenue within six months. Received the CIB Excellence Award (2021)."

########################### Experience ##############################
experience:
  enable : true
  title : "Experience"
  experience_list:
    # experience item loop
    - name : "Manager: Data Engineering"
      company : "MTN Group - FinTech / BankTech: "
      duration : "2023-Present"
      content : "Leading the design and delivery of the lakehouse data platform and pipelines behind digital lending products across multiple African markets, including daily credit vintage calculations in Spark SQL on Microsoft Fabric. I set the team's engineering standards for code review, testing and CI/CD, and build AI agents in Microsoft Fabric and Copilot Studio that deliver automated weekly reports."
    - name : "Solution Architect, Team Lead"
      company : "MTN Group - Strategy & Transformation: "
      duration : "2025-2026"
      content : "Led a team of five engineers to design, build and launch the Decision Management Framework AI Assistant, a conversational Generative AI tool that helps MTN Group executives retrieve knowledge. I defined the solution architecture, covering the embedding pipeline, vector search with pgvector and Azure OpenAI models orchestrated with Azure Prompt flow, and translated business requirements into technical design."
    - name : "AI Engineering Course Developer"
      company : "FourthRev - University of Cambridge: "
      duration : "2026-Present"
      content : "Developing AI engineering course material for industry-aligned learning programmes."
    - name : "Technical Engineering Lead (Part-time)"
      company : "Reech - Startup: "
      duration : "2022-Present"
      content : "Leading a five-person engineering team building cloud infrastructure and backend capabilities for real-time recommendation features."
    - name : "Lecturer: Software Engineering"
      company : "HyperionDev: "
      duration : "2024-2025"
      content : Delivered advanced instruction in data structures, algorithms and software engineering for industry professionals. I also taught software engineering using Python and JavaScript, and led courses on Machine Learning Fundamentals for bootcamp students.
    - name : "Senior Machine Learning Engineer & Cloud Architect"
      company : "Capitec Bank - Business Banking: "
      duration : "2022-2023"
      content : "Architected the migration of machine learning infrastructure to the cloud and implemented MLOps covering automated testing, deployment, experiment tracking, model management with MLflow and model monitoring. I also designed governance controls for production machine learning and developed customer segmentation to identify high-value business banking customers."
    - name : "Senior Machine Learning Engineer (Lead Consultant)"
      company : "Entelect - Standard Bank Corporate and Investment Banking: "
      duration : "2019-2022"
      content : "Led a small team of Data Engineers, Software Engineers and Data Scientists to build FX Tips, a data-driven tool that recommends Forex products for corporate clients to buy or sell. I wrote the very first lines of code for the project and built its cloud infrastructure and production machine learning components, with model monitoring and drift detection. I also applied natural language processing to incident reporting, and built the backend of an in-house, Docker-based API that automated Forex reports for the Risk teams."

    # # experience item loop
    # - name : "PhD Candidate"
    #   company : "University of the Witwatersrand: "
    #   duration : "2019-Paused"
    #   content : "Investigating the feasibility and perfomance of using Binary Neural Networks (BNN) on current benchmark tasks. The aim is to reduce the load of on GPU from arithmetic operations with huge matrices made of 32 or 64 floating point numbers."

    # experience item loop
    - name : "Part-Time Lecturer"
      company : "University of the Witwatersrand: "
      duration : "2019-2021"
      content : "Lectured 1st and 2nd year students on Introduction to Programming using C++ and Python, Data Structures and Algorithms, and Computer Networks."
      
    # experience item loop
    - name : "Machine Learning Engineer"
      company : "Retro Rabbit - Nedbank: "
      duration : "2019"
      content : "Worked on [Avo by Nedbank](https://www.avo.africa/). I wrote the initial customer segmentation logic to group the potential customers by spending habits. I was also closely involved in improving the customer experience by collecting customer data from both the app and other sources to propose better products."
    - name : "Machine Learning Engineer"
      company : "Retro Rabbit - Kalido: "
      duration : "2018-2019"
      content : "Worked on [Kalido](https://www.kalido.me/). My role was mainly to maintain and improve the Machine Learning models for the systems on AWS Cloud. This involved reading new papers, A/B testing, creating custom datasets and training models. I improved matching algorithm performance by approximately 75%."


############################### Skill #################################
skill:
  enable : true
  title : "Skills"
  skill_list:
    - name : "Data Engineering"
    - name : "Machine Learning"
    - name : "Microsoft Fabric"
    - name : "Apache Airflow"
    - name : "Python"
    - name : "SQL"
    - name : "Generative AI"
    - name : "AI Agents"
    - name : "MLOps"
    - name : "Cloud Architecture"
    - name : "Technical Leadership"
    - name : "Credit Risk Analytics"

############################# Education ###############################
# listed under the skills, in this order
credentials:
  - title : "Education"
    items:
      - name : "MSc in Computer Science (Computer Vision)"
        detail : "University of the Witwatersrand, 2017-2018"
      - name : "BSc Honours in Computer Science with Distinction"
        detail : "University of the Witwatersrand, 2016"
      - name : "BSc in Computer Science and Mathematics"
        detail : "University of Zululand, 2012-2014"
  - title : "Certifications"
    items:
      - name : "Microsoft Certified: Azure Fundamentals"
        detail : "AZ-900"
      - name : "Microsoft Certified: Azure Data Fundamentals"
        detail : "DP-900"
      - name : "Microsoft Certified: Azure AI Fundamentals"
        detail : "AI-900"
      - name : "AWS Certified Solutions Architect - Associate"
        detail : "Expired May 2026"
      - name : "AWS Certified Cloud Practitioner"
        detail : "Expired May 2026"
  - title : "Publications"
    items:
      - name : "[Automated Parking Space Detection Using Convolutional Neural Networks](https://arxiv.org/abs/2106.07228)"
        detail : "J. Nyambal and R. Klein, PRASA-RobMech, IEEE, 2017"
  - title : "Awards and Community"
    items:
      - name : "Winner, RAISE Your Hack 2025"
        detail : "Global AI Hackathon, MTN Group, 2025"
      - name : "3rd Place, Deep Learning Indaba Competition"
        detail : "Automated Parking Detection, 2017"
      - name : "Technical Reviewer"
        detail : "Black in AI Workshop, NeurIPS, 2019-2024"
      - name : "Speaker, Future of Work in Data and AI"
        detail : "University of Limpopo, 2025"

# custom style
custom_class: "" 
custom_attributes: "" 
custom_css: ""
---

I'm Julien, an AI & Data Architect. I currently manage data engineering at MTN Group FinTech, where my team builds the data platform behind lending products for MTN Mobile Money (MoMo) subscribers. I also develop AI engineering courses at FourthRev - University of Cambridge.

I have more than eight years' experience taking systems from first prototype to production across banking and telecoms, spanning machine learning, data platforms and, more recently, Generative AI. What drives me is seeing code running in production and solving a real-world problem.
