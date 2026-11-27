## Model Development & Evaluation Workflow

The following workflow illustrates the end-to-end process of developing and evaluating machine learning models for support ticket classification, including dataset preparation, text representation benchmarking, classical machine learning, multi-task transformer fine-tuning, model comparison, and final model selection for deployment.

```mermaid
flowchart TD
    A("Labeled Support Tickets Dataset<br/>Category / Subdomain / Priority Labels")
    B("Exploratory Data Analysis")
    C("Deterministic Preprocessing")
    D("Train / Validation / Test Split")

    A --> B --> C --> D

    %% Initial Experimentation Branch
    D --> E("Representative Stratified Training Sample<br/>For Experimentation & Model Selection")

    E --> E1("Deterministic Text Cleaning & Normalization<br/>No Learned Parameters")
    E1 --> E2("Stratified Train / Validation Folds<br/>Cross-Validation")

    E2 --> F("Fold-wise Text Representation Benchmarking<br/>Fit on Training Fold<br/>Transform Validation Fold")

    F --> F1("Count BoW")
    F --> F2("TF-IDF")
    F --> F3("TF-IDF N-grams (1,2)")
    F --> F4("Word2Vec (Mean Pooling)")
    F --> F5("Sentence-BERT (Frozen Encoder)")

    F1 --> G1("Logistic Regression")
    F1 --> G2("Linear SVM")
    F1 --> G3("Multinomial Naive Bayes")

    F2 --> G1
    F2 --> G2
    F2 --> G3

    F3 --> G1
    F3 --> G2
    F3 --> G3

    F4 --> G1
    F4 --> G2

    F5 --> G1
    F5 --> G2

    G1 --> H("Cross-Validation & Performance Comparison")
    G2 --> H
    G3 --> H

    H --> I("Select Best Representation + Classifier<br/>Combination for Each Task")

    I --> J("Classical ML Development<br/>Initial Training on Representative Sample")

    J --> J1("Category Classifier")
    J --> J2("Priority Classifier")
    J --> J3("Subdomain Classifier")

    %% Transformer Experimentation
    K("Pretrained Language Model")
    K --> L("Shared Transformer Encoder<br/>+ 3 Task-Specific Classification Heads")
    E2 --> M("Joint Multi-Task Fine-Tuning<br/>On Training Fold")
    L --> M

    M --> M1("Category Head")
    M --> M2("Priority Head")
    M --> M3("Subdomain Head")

    %% Model Comparison
    J1 --> N1("Category Model Comparison")
    M1 --> N1

    J2 --> N2("Priority Model Comparison")
    M2 --> N2

    J3 --> N3("Subdomain Model Comparison<br/>Before Masking")
    M3 --> N3

    N1 --> O1("Select Category Model")
    N2 --> O2("Select Priority Model")

    %% Hierarchical Subdomain Selection
    O1 --> H1("Out-of-Fold Predicted Category")
    H1 --> H2("Subdomain Candidate Filtering<br/>Based on Predicted Category")
    H2 --> H3("Restricted Subdomain Prediction<br/>Only Allowed Classes")

    N3 --> H3
    N3 --> O3("Select Subdomain Model")
    H3 --> O3

    %% Final Training Branch
    D --> FULL("Full Training Data<br/>Training + Validation")

    FULL --> FT("Deterministic Text Cleaning & Normalization<br/>On Full Development Data")

    FT --> FR("Fit Selected Representation &<br/>Feature Transformations")

    FR --> TRAIN_DATA("Transformed Training Data<br/>Final Development Features")

    O1 --> R("Final Training of Selected Models")
    O2 --> R
    O3 --> R
    TRAIN_DATA --> R

    %% Independent Final Test Processing
    D --> TEST("Untouched Test Set")

    TEST --> TP("Deterministic Text Cleaning & Normalization<br/>Independent Test Processing")

    TP --> TR("Apply Selected Representation / Embedder<br/>Transform / Encode Only")

    FR --> TR

    TR --> TEST_DATA("Transformed Test Data<br/>Final Test Features")

    %% Final Evaluation
    R --> P("Final Evaluation on Untouched Test Set")
    TEST_DATA --> P

    P --> Q("Deploy Selected Models")
    Q --> S("Department Routing Logic<br/>Business Rules - No Separate Model")

    %% Styling
    classDef data fill:#DCEAFE,stroke:#3976B9,color:#17365D
    classDef classical fill:#DDF3E4,stroke:#32945B,color:#174D2C
    classDef deep fill:#EDE3FA,stroke:#8961B5,color:#45276B
    classDef decision fill:#FFF0CE,stroke:#C28B27,color:#624511
    classDef output fill:#D9F0EA,stroke:#278A70,color:#164B3D

    class A,B,C,D,E,E1,E2,FULL,FT,FR,TRAIN_DATA,TEST,TP,TR,TEST_DATA data
    class F,F1,F2,F3,F4,F5,G1,G2,G3,H,I,J,J1,J2,J3 classical
    class K,L,M,M1,M2,M3 deep
    class N1,N2,N3,O1,O2,O3,H1,H2,H3 decision
    class R,P,Q,S output
```
