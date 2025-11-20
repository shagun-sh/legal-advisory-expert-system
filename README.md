# ⚖️ Legal Advisory Expert System (Python + Prolog)

This project is an AI-driven **legal advisory expert system** designed to help users understand legal provisions, punishments, and recommended actions for various common offences such as theft, cyber fraud, harassment, domestic violence, and more.

The system uses:

- **Python** → for user interface, menus, and Prolog communication  
- **SWI-Prolog** → for knowledge-base rules, reasoning, and legal advice  
- **kb.pl** → Prolog knowledge base containing 50+ legal entries  
- **Helplines** → case-specific + general emergency support

## 🚀 Features

- Menu-driven chatbot-style interface  
- 5 major legal categories  
- 50+ detailed legal scenarios  
- Each entry contains:
  - Law name  
  - Relevant IPC/IT Act sections  
  - Punishments / remedies  
  - Step-by-step recommended actions  
  - Case-specific helpline numbers  
- Integration with **SWI-Prolog** for reasoning  
- General national helplines (112, 181, 1098 etc.)

- 
It contains:
- `law(id, title, section, punishment, steps).`
- `helpline_for(id, text).`
- `helpline_general(text).`
- `advice_formatted(id).`
- `helpline_show.`

## 🛠️ Technologies Used

| Technology | Purpose |
|-----------|---------|
| **Python** | User interface (menu, input handling) |
| **SWI-Prolog** | Reasoning engine |
| **subprocess module** | Communicating Python ↔ Prolog |
| **Colab** | Running environment |
| **kb.pl** | Knowledge base of all rules |

## 🧭 How to Run the Project (Colab)

1. Install SWI-Prolog  
   ```bash
   !apt-get update -qq
   !apt-get install -y -qq swi-prolog
2. Load the knowledge base
3. Run the Python menu UI (provided in notebook).

 📞 Helplines Provided
Emergency Police: 112
Women Helpline: 181
Child Helpline: 1098
National Cyber Crime Portal: cybercrime.gov.in
DLSA Free Legal Aid: nalsa.gov.in
Case-specific helplines for every issue









