# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE:01/12/26                                                                        
### REGISTER NUMBER : 212223060201
# EXPERIMENT 4 – ADVANCED PROMPT ENGINEERING TECHNIQUES

### Aim
To implement advanced prompting techniques such as Zero-shot, Few-shot, Chain of Thought, Persona, Reverse, Graph and Active Prompting using an engineering case study, and evaluate the outputs based on reasoning, correctness and token usage.

### Use Case: Smart Irrigation System

A smart irrigation system uses soil moisture, temperature and weather conditions to decide when and how much water should be supplied to crops.

## 1. Zero-shot Prompting

**Prompt:**
> You are an AI assistant. Based on soil moisture, temperature and weather conditions, decide whether irrigation is required and explain your decision.

**Expected Output:**  
The AI directly gives a decision without any example.

---

## 2. Few-shot Prompting

**Prompt:**
> Examples:  
> Soil moisture: 20% → Irrigation: Required  
> Soil moisture: 75% → Irrigation: Not Required  
>
> Now analyse:  
> Soil moisture: 35%  
> Temperature: 32°C  
> Weather: Sunny  
>
> Decide whether irrigation is required.

**Expected Output:**  
Irrigation is required because the soil moisture is low and the temperature is high.

---

## 3. Chain of Thought Prompting

**Prompt:**
> Analyse the soil moisture, temperature and weather conditions step-by-step. Determine whether irrigation is required and give the final decision.

**Expected Output:**  
The AI considers each input before giving the final irrigation decision.

---

## 4. Persona Pattern

**Prompt:**
> Act as an agricultural IoT engineer. Analyse the following sensor readings and recommend whether irrigation should be activated.  
> Soil moisture: 30%, Temperature: 34°C, Weather: Sunny.

**Expected Output:**  
The AI responds from the perspective of an agricultural IoT engineer.

---

## 5. Reverse Prompting

**Prompt:**
> Create a suitable prompt that can be used to determine whether a smart irrigation system should activate its water pump using soil moisture, temperature and weather conditions.

**Expected Output:**  
The AI generates an appropriate prompt for solving the smart irrigation decision problem.

---

## 6. Graph Prompting

**Prompt:**
> Represent the smart irrigation decision as a graph using these nodes:  
> Soil Moisture → Temperature → Weather → Irrigation Decision.  
> Explain the relationship between the nodes.

**Expected Output:**

```text
Soil Moisture ──┐
                ↓
Temperature ───→ Irrigation Decision
                ↑
Weather ────────┘
```

---

## 7. Active Prompting

**Prompt:**
> Ask me the most important questions required to decide whether irrigation is needed. After receiving my answers, analyse the conditions and give the irrigation decision.

**Expected Output:**  
The AI first asks for important missing information and then makes the decision.

---

# Evaluation

The prompts can be evaluated using three parameters:

| Prompt Type | Reasoning | Correctness | Token Usage |
|---|---|---|---|
| Zero-shot | Medium | Good | Low |
| Few-shot | Good | Very Good | Medium |
| Chain of Thought | High | Very Good | High |
| Persona | Good | Good | Medium |
| Reverse | Medium | Good | Medium |
| Graph | High | Very Good | Medium |
| Active | High | Very Good | Medium |

### Result
Advanced prompting techniques were successfully implemented for the Smart Irrigation case study. Few-shot, Chain of Thought, Graph and Active Prompting provided better structured reasoning and decision-making, while Zero-shot Prompting required fewer tokens.
