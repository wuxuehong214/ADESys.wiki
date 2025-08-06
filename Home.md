Welcome to the ADESys wiki!


## Abstract
Identifying Adverse Drug Events (ADE) from clinical course records presents a long-standing challenge in the field of natural language processing, primarily due to the semantic complexity and domain-specificity of clinical texts. The development of Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG) offers new possibilities for addressing this challenge. However, when applying these technologies to ADE identification research, several constraints remain, including the construction of domain knowledge bases, the design of efficient retrieval mechanisms, the formulation of precise prompts, and the high threshold for clinicians' use. To address these constraints, this paper presents ADESys, a system specifically designed to support research on ADE identification tasks through the integration of LLM and RAG. ADESys adopts a modular architecture that encompasses the entire research workflow, including dataset management and annotation, knowledge organization, LLM model integration, prompt optimization, and experimental validation. By providing an open and extensible platform, it enables researchers to explore each technical component of the LLM-RAG integration process, thereby enabling in-depth ADE identification research. This paper details the design, implementation, and key features of ADESys, highlighting its role as a comprehensive tool for advancing ADE identification research. 

##  Overview of the ADESys Modules
![Overview of the ADESys Modules](pics/aqdesys.png " Overview of the ADESys Modules")


## ADESys Online Available

ADESys provides online access, but registration of account information is required.   [Visit Now](http://www.morninginnovation.com:28000/ "ADESys Website")

 ⚠️*Please note that newly registered accounts only support access to the ADE Identification Demo. For additional operational permissions, an application is required. Please send an email to wuxuehong214@163.com.*

The system defaults to the login page upon access, as shown below.
![Login](pics/login.png "Login")


## ADESys Functional Demonstration

### ADE Identification Demo
The ADE Identification Demo page provides a demonstration of ADE (Adverse Drug Event) identification capabilities. Users are required to select a large language model, a Prompt template, and—if the Prompt template is of the RAG (Retrieval-Augmented Generation) type—further choose an ADE case knowledge base, text segmentation method, knowledge retrieval similarity threshold, and the topN parameter. Additionally, users need to input the medical record document containing the disease course to be analyzed. By clicking the "Analyze" button, ADE identification analysis can be initiated. The analysis results will highlight the text describing adverse drug events in the original medical record (if such events exist), output ADE identification results that adhere to the ADE JSON Schema, and provide the Prompt used to drive the large language model's generation. As shown in the following figure.

![demo](pics/ade_identification_demo.png "demo")

### Dataset and Annotation

#### ADE JSON SCHEMA
ADE JSON Schema, a JSON-based annotation specification for ADEs. This specification identifies the sentences in course record that describe ADEs, as well as the list of drug entities to be extracted and the list of adverse drug reaction entities that are suspected to have a causal relationship with the list of drug entities. Through an annotation review mechanism, a standardized dataset and an ADE case knowledge base are ultimately constructed.
```
{
	"type": "array",
	"items": {
		"type": "object",
		"properties": {
			"sentence": {
				"type": "string",
				"description": "Description of suspected ADE"
			},
			"drugs": {
				"type": "array",
				"items": {
					"type": "string"
				},
                "description": "Drug entities causing adverse reactions"
			},
			"reactions": {
				"type": "array",
				"items": {
					"type": "string"
				},
				"description": "Adverse reactions caused by drugs"
			}
		}
	}
}
```

#### Standard Dataset
The objective of the standard dataset is to construct, manage, maintain, and annotate a standardized reference set comprising pairs of medical progress notes and their corresponding adverse drug event (ADE) information. This aims to serve as an evaluation benchmark for subsequent ADE identification methods, as illustrated in the following figure.
![standard dataset](pics/standard_dataset.png "standard dataset")

#### Standard Dataset Annotation
ADESys supports online annotation of clinical course records, facilitating the construction of standard reference datasets and ADE case knowledge bases. The annotation results comply with the ADE JSON Schema specification, which requires annotating the sentences in the original course records that describe adverse drug reaction events, as well as the drug entities and the causally related adverse reaction entities contained therein, as shown in the following. To improve annotation efficiency, the system also supports LLM model-based assisted annotation, and provides a range of auxiliary functions such as formatted display of annotation results, format verification, and result rollback.
![standard dataset](pics/standard_annotation.png "standard dataset")


### Prompt Module
In LLM&RAG-based research, prompt engineering is an important and time-consuming task that requires continuous exploration and experimentation to obtain better prompts.The management of Prompt templates is illustrated in the figure below.
![prompts](pics/prompts.png "prompts")
When creating a new prompt template, you need to provide the template name, prompt type (RAG or non-RAG), template description, system instruction, and user instruction. Both system and user instructions should use %s as a placeholder to facilitate the insertion of retrieved knowledge and clinical progress note content. As shown in the following figure.
![prompts](pics/prompt_add.png "prompts")
