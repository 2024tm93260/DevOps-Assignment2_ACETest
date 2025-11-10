ACEest Fitness & Gym — V1.3
A comprehensive Flask API that models workout logging, diet planning, and progress tracking for ACEest Fitness and Gym, packaged with unit tests, Dockerfile, and a GitHub Actions CI pipeline.

Project Layout.
├── app/
│   ├── __init__.py
│   ├── app.py            # Flask app (app factory: create_app())
│   └── templates/        # HTML templates
│       └── index.html    # Web UI interface
├── tests/
│   ├── conftest.py       # Test configuration
│   └── test_app.py       # Pytest unit tests
├── .github/workflows/
│   └── CI.yml            # GitHub Actions pipeline
├── ACEest_Fitness.py     # Original Tkinter app (V1.0)
├── ACEest_Fitness-V1.1.py # Enhanced version with categories
├── ACEest_Fitness-V1.2.py # Tabbed interface with 3 tabs
├── ACEest_Fitness-V1.2.1.py # Advanced version with 4 tabs + charts
├── ACEest_Fitness-V1.2.2.py # Enhanced UI styling and UX improvements
├── ACEest_Fitness-V1.2.3.py # Professional color palette and modern design
├── ACEest_Fitness-V1.3.py # Complete version with PDF reports, BMI/BMR
├── Dockerfile
├── kubernetes
 └── file-k8s-ab.yml
 └── file-k8s-shadow.yml
 └── k8s-blue-green.yml
 └── k8s-canary.yml
 └── k8s-deployment.yml
└── k8s-shadow.yml
├── requirements.txt
├── .gitignore
├── entrypoint.sh
├── jenkinsfile
├── sonar-project.properties
└── README.md
