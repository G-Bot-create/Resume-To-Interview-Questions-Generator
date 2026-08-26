# API Contract -Resume-To-Interview Questions Generator
Base URL(development):http://localhost:8000
###POST/upload-resume

**Request:**multipart/form-data with a PDF file field named 
**Response:**
{

"user_id": "string",
"skills" :["Python","RAG","LangChain","LangGraph","Machine learning","Deep Learning","TensorFlow","Data Structure & Algorithms",
"NLP","Prompt Engineering","Vector DataBases(Chroma/FAISS),"SQL","Git/GitHub","PyTorch","SkLearn"],

"projects":["string"],

"domain_weights":{"dsa":0.5,"ai_ml":0.5}

}
---
###POST/start-session

**Request:**

{
"user_id":"string",
"domain_weights": {"dsa":0.5,"ai_ml:0.5}

}

**Response:**

{
"session_id":"string",
"first_question":{

"id":string",

"question":"string",

"topic":"string",

"domain":"dsa | ai_ml",

"difficulty":"easy | medium| hard"

}

}
---
###POST/ submit-answer

**Request:**

{

"session_id":"string",

"question_id":"string",

"answer":"string"

}

**Response:**

{
"score":7,

"domain":"dsa",

"breakdown":
{
"correctness":8,

"edge_case":5,

"clarity":7,

"time_complexity": 6,

"space_complexity":7

},
"feedback":"string",

"score":7,

"domain": "ai_ml",

"breakdown":
{
"correctness":8,

"depth":8,

"problem_understanding": 7,

"clarity":7

},
"feedback":"string"

"next_question":
{
"id":"string",

"questions":"string",

"topics": "string",

"domain":"dsa | ai_ml",

"difficulty": "easy| medium | hard",


}
}
##GET/progress/{user_id}

**Response:**

{

"weak_topics":["graphs","attention_mechanisms"],

"strong_topics":["arrays","regularization"],

"recommended_topics":{

"graphs":{

"related":["trees","dynamic_programming"],

"reason":"Low edge_case (4.2)-try these to reinforce pattern
recognition"

}

"attention_mechanisms":["transformers","embedding"]

},

"history":[
{
"session_id":"string",

"date":"string",

"avg_score":7.2
}

]

}



