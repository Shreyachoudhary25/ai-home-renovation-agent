# 🏠 AI Home Renovation Planner

An AI-powered multi-agent home renovation assistant built using Google's Agent Development Kit (ADK) and Gemini models. The system helps users analyze room images, generate renovation plans, estimate renovation costs, and create renovation visualizations through specialized AI agents.

## 🚀 Features

* 📸 Room image analysis and assessment
* 🎨 Interior design recommendation generation
* 💰 Renovation cost estimation
* 🏗️ Multi-agent workflow for renovation planning
* 🖼️ AI-powered renovation rendering generation
* ✏️ Rendering refinement and editing
* 🤖 Intelligent request routing between specialized agents

## 🧠 Multi-Agent Architecture

### HomeRenovationPlanner

Acts as the central coordinator and routes user requests to specialized agents.

### VisualAssessor

* Analyzes uploaded room images
* Identifies room type and condition
* Extracts design requirements
* Understands inspiration images

### DesignPlanner

* Creates detailed renovation plans
* Recommends materials and color palettes
* Suggests layouts and storage solutions
* Produces actionable renovation specifications

### ProjectCoordinator

* Generates project timelines
* Creates budget breakdowns
* Coordinates renovation workflow
* Produces renovation renderings

### RenderingEditor

* Modifies previously generated renderings
* Applies user-requested design changes
* Iteratively improves renovation concepts

## 🛠️ Tech Stack

* Python
* Google Agent Development Kit (ADK)
* Gemini Models
* Streamlit
* Pydantic
* Python Dotenv

## 📂 Project Structure

```text
ai_home_renovation_agent/
├── agent.py
├── tools.py
├── requirements.txt
├── __init__.py
├── README.md
└── .gitignore
```

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Shreyachoudhary25/ai-home-renovation-agent.git
cd ai-home-renovation-agent
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file:

```env
GEMINI_API_KEY=YOUR_API_KEY
```

### Run the Application

```bash
adk web
```

## 🎯 Example Use Cases

* Kitchen renovation planning
* Bathroom remodeling visualization
* Living room redesign suggestions
* Budget estimation for renovation projects
* Interior design inspiration generation

## 📈 Future Enhancements

* Contractor recommendations
* Material price comparison
* 3D room visualization
* AR-based renovation previews
* Personalized style recommendation engine

## 👩‍💻 Author

**Shreya Choudhary**

B.Tech Computer Science Engineering Student | AI & Software Development Enthusiast
