# 🧠 Deep Learning - Arquitecturas y Redes Neuronales

## 🔥 Introducción a las Redes Neuronales

```mermaid
graph TB
    Input[Entrada<br/>Input Layer] --> Hidden1[Capa Oculta 1<br/>Hidden Layer 1]
    Hidden1 --> Hidden2[Capa Oculta 2<br/>Hidden Layer 2]
    Hidden2 --> Hidden3[Capa Oculta 3<br/>Hidden Layer 3]
    Hidden3 --> Output[Salida<br/>Output Layer]
    
    subgraph "Componentes de una Neurona"
        Neuron[🧠 Neurona]
        Weights[⚖️ Pesos]
        Bias[➕ Sesgo]
        Activation[🔥 Función de Activación]
        
        Neuron --> Weights
        Neuron --> Bias
        Neuron --> Activation
    end
    
    style Input fill:#74b9ff
    style Hidden1 fill:#55a3ff
    style Hidden2 fill:#55a3ff
    style Hidden3 fill:#55a3ff
    style Output fill:#0984e3
    style Neuron fill:#fd79a8
```

## ⚡ Funciones de Activación

```mermaid
graph LR
    Activations[🔥 Funciones de Activación]
    
    Activations --> Linear[📈 Lineal<br/>f(x) = x]
    Activations --> Sigmoid[🌊 Sigmoid<br/>f(x) = 1/(1+e^-x)]
    Activations --> Tanh[📊 Tanh<br/>f(x) = tanh(x)]
    Activations --> ReLU[⚡ ReLU<br/>f(x) = max(0,x)]
    Activations --> LeakyReLU[🔓 Leaky ReLU<br/>f(x) = max(αx,x)]
    Activations --> ELU[🌀 ELU<br/>f(x) = x if x>0 else α(e^x-1)]
    Activations --> Swish[🌪️ Swish<br/>f(x) = x*sigmoid(x)]
    Activations --> GELU[🎯 GELU<br/>f(x) = x*Φ(x)]
    
    style ReLU fill:#00b894
    style LeakyReLU fill:#fd79a8
    style Sigmoid fill:#74b9ff
    style GELU fill:#e84393
```

### Características de las Funciones de Activación:

```mermaid
graph TB
    Properties[📊 Propiedades]
    
    Properties --> NonLinearity[🌀 No Linealidad]
    Properties --> Differentiable[📈 Diferenciabilidad]
    Properties --> Range[📏 Rango]
    Properties --> Computational[⚡ Eficiencia Computacional]
    
    NonLinearity --> Essential[Esencial para<br/>aprender patrones complejos]
    Differentiable --> Backprop[Necesario para<br/>backpropagation]
    Range --> Bounded[Acotado vs<br/>No acotado]
    Computational --> Speed[Velocidad de<br/>cálculo]
    
    style Properties fill:#6c5ce7
    style NonLinearity fill:#74b9ff
    style Differentiable fill:#00b894
    style Range fill:#fd79a8
    style Computational fill:#e84393
```

## 🖼️ Redes Neuronales Convolucionales (CNN)

```mermaid
graph LR
    Input[🖼️ Imagen de Entrada<br/>224x224x3] --> Conv1[🔍 Capa Convolucional<br/>+ ReLU]
    Conv1 --> Pool1[📉 Max Pooling]
    Pool1 --> Conv2[🔍 Capa Convolucional<br/>+ ReLU]
    Conv2 --> Pool2[📉 Max Pooling]
    Pool2 --> Flatten[🔄 Flatten]
    Flatten --> FC1[🔗 Fully Connected]
    FC1 --> FC2[🔗 Fully Connected]
    FC2 --> Output[📊 Clasificación]
    
    style Input fill:#e17055
    style Conv1 fill:#74b9ff
    style Conv2 fill:#74b9ff
    style Pool1 fill:#00b894
    style Pool2 fill:#00b894
    style Output fill:#fd79a8
```

### Operaciones en CNN:

```mermaid
flowchart TD
    subgraph "🔍 Convolución"
        Kernel[Kernel/Filtro<br/>3x3, 5x5, 7x7]
        Stride[Stride<br/>Paso del filtro]
        Padding[Padding<br/>Relleno de bordes]
        
        Kernel --> FeatureMap[Feature Map<br/>Mapa de características]
        Stride --> FeatureMap
        Padding --> FeatureMap
    end
    
    subgraph "📉 Pooling"
        MaxPool[Max Pooling<br/>Valor máximo]
        AvgPool[Average Pooling<br/>Valor promedio]
        GlobalPool[Global Pooling<br/>Toda la feature map]
        
        MaxPool --> Reduction[Reducción<br/>de dimensiones]
        AvgPool --> Reduction
        GlobalPool --> Reduction
    end
    
    subgraph "🔧 Normalización"
        BatchNorm[Batch Normalization<br/>Normaliza por lote]
        LayerNorm[Layer Normalization<br/>Normaliza por capa]
        InstanceNorm[Instance Normalization<br/>Normaliza por instancia]
    end
    
    style Kernel fill:#74b9ff
    style MaxPool fill:#00b894
    style BatchNorm fill:#fd79a8
```

## 📝 Redes Neuronales Recurrentes (RNN)

```mermaid
graph LR
    subgraph "🔄 RNN Básica"
        X1[x₁] --> RNN1[RNN]
        X2[x₂] --> RNN2[RNN]
        X3[x₃] --> RNN3[RNN]
        X4[x₄] --> RNN4[RNN]
        
        RNN1 --> RNN2
        RNN2 --> RNN3
        RNN3 --> RNN4
        
        RNN1 --> Y1[y₁]
        RNN2 --> Y2[y₂]
        RNN3 --> Y3[y₃]
        RNN4 --> Y4[y₄]
    end
    
    style RNN1 fill:#74b9ff
    style RNN2 fill:#74b9ff
    style RNN3 fill:#74b9ff
    style RNN4 fill:#74b9ff
```

### Problemas de las RNN y Soluciones:

```mermaid
graph TB
    Problems[⚠️ Problemas de RNN]
    
    Problems --> Vanishing[🔥 Gradiente que Desaparece]
    Problems --> Exploding[💥 Gradiente Explosivo]
    Problems --> Memory[🧠 Memoria Limitada]
    
    Vanishing --> LSTM[🔒 LSTM<br/>Long Short-Term Memory]
    Vanishing --> GRU[🚪 GRU<br/>Gated Recurrent Unit]
    
    Exploding --> Clipping[✂️ Gradient Clipping]
    Exploding --> Norm[📏 Gradient Normalization]
    
    Memory --> Attention[👁️ Attention Mechanism]
    Memory --> Transformer[🔄 Transformer]
    
    style Problems fill:#ff6b6b
    style LSTM fill:#00b894
    style GRU fill:#fd79a8
    style Transformer fill:#e84393
```

### Arquitectura LSTM:

```mermaid
graph TB
    subgraph "🔒 LSTM Cell"
        Input[📥 Input]
        
        ForgetGate[🗑️ Forget Gate<br/>¿Qué olvidar?]
        InputGate[📥 Input Gate<br/>¿Qué actualizar?]
        OutputGate[📤 Output Gate<br/>¿Qué output?]
        
        CellState[🧠 Cell State<br/>Memoria a largo plazo]
        HiddenState[🔄 Hidden State<br/>Output actual]
        
        Input --> ForgetGate
        Input --> InputGate
        Input --> OutputGate
        
        ForgetGate --> CellState
        InputGate --> CellState
        CellState --> OutputGate
        OutputGate --> HiddenState
    end
    
    style ForgetGate fill:#ff6b6b
    style InputGate fill:#74b9ff
    style OutputGate fill:#00b894
    style CellState fill:#fd79a8
```

## 🔄 Arquitectura Transformer

```mermaid
graph TB
    subgraph "🔄 Transformer Architecture"
        Input[📥 Input Embeddings] --> PosEnc[➕ Positional Encoding]
        PosEnc --> Encoder[🔍 Encoder Stack]
        
        subgraph "🔍 Encoder"
            MultiHead1[👁️ Multi-Head Attention]
            AddNorm1[➕ Add & Norm]
            FFN1[🔗 Feed Forward]
            AddNorm2[➕ Add & Norm]
            
            MultiHead1 --> AddNorm1
            AddNorm1 --> FFN1
            FFN1 --> AddNorm2
        end
        
        Encoder --> Decoder[🎯 Decoder Stack]
        
        subgraph "🎯 Decoder"
            MaskedAttn[🎭 Masked Multi-Head Attention]
            AddNorm3[➕ Add & Norm]
            CrossAttn[🔗 Cross Attention]
            AddNorm4[➕ Add & Norm]
            FFN2[🔗 Feed Forward]
            AddNorm5[➕ Add & Norm]
            
            MaskedAttn --> AddNorm3
            AddNorm3 --> CrossAttn
            CrossAttn --> AddNorm4
            AddNorm4 --> FFN2
            FFN2 --> AddNorm5
        end
        
        Decoder --> Output[📤 Output Probabilities]
    end
    
    style Input fill:#e17055
    style Encoder fill:#74b9ff
    style Decoder fill:#00b894
    style Output fill:#fd79a8
```

### Self-Attention Mechanism:

```mermaid
graph LR
    subgraph "👁️ Self-Attention"
        Query[🔍 Query<br/>Q = XW_Q]
        Key[🔑 Key<br/>K = XW_K]
        Value[💎 Value<br/>V = XW_V]
        
        Query --> Attention[⚡ Attention<br/>softmax(QK^T/√d_k)]
        Key --> Attention
        Attention --> Output[📊 Output<br/>Attention × V]
        Value --> Output
    end
    
    subgraph "🔄 Multi-Head"
        Head1[Head 1]
        Head2[Head 2]
        Head3[Head 3]
        HeadN[Head N]
        
        Head1 --> Concat[🔗 Concatenate]
        Head2 --> Concat
        Head3 --> Concat
        HeadN --> Concat
        
        Concat --> Linear[📈 Linear Projection]
    end
    
    style Query fill:#74b9ff
    style Key fill:#00b894
    style Value fill:#fd79a8
    style Attention fill:#e84393
```

## 🎨 Redes Generativas Adversarias (GAN)

```mermaid
graph LR
    Noise[🎲 Ruido Aleatorio<br/>z ~ N(0,1)] --> Generator[🎨 Generador<br/>G(z)]
    Generator --> Fake[🖼️ Imagen Falsa<br/>G(z)]
    
    Real[🖼️ Imagen Real<br/>x] --> Discriminator[🔍 Discriminador<br/>D(x)]
    Fake --> Discriminator
    
    Discriminator --> RealProb[📊 P(Real)]
    Discriminator --> FakeProb[📊 P(Fake)]
    
    subgraph "🎯 Entrenamiento Adversario"
        GenLoss[💔 Pérdida Generador<br/>min log(1-D(G(z)))]
        DiscLoss[💔 Pérdida Discriminador<br/>max log(D(x)) + log(1-D(G(z)))]
    end
    
    style Generator fill:#00b894
    style Discriminator fill:#fd79a8
    style GenLoss fill:#e84393
    style DiscLoss fill:#74b9ff
```

### Variantes de GAN:

```mermaid
mindmap
  root((GAN Variants))
    Conditional GAN
      Class Labels
      Text Descriptions
      Segmentation Maps
    Style Transfer
      CycleGAN
      StyleGAN
      Pix2Pix
    Architecture
      DCGAN
      WGAN
      Progressive GAN
    Applications
      Image Generation
      Data Augmentation
      Super Resolution
      Inpainting
```

## 🏗️ Arquitecturas Modernas

### ResNet - Residual Networks:

```mermaid
graph LR
    Input[📥 Input] --> Conv1[🔍 Conv Layer]
    Conv1 --> ResBlock1[🔄 Residual Block 1]
    ResBlock1 --> ResBlock2[🔄 Residual Block 2]
    ResBlock2 --> ResBlockN[🔄 Residual Block N]
    ResBlockN --> Output[📤 Output]
    
    subgraph "🔄 Residual Block"
        X[x] --> F[F(x)<br/>Conv + ReLU + Conv]
        X --> Skip[⤴️ Skip Connection]
        F --> Add[➕]
        Skip --> Add
        Add --> ReLU[🔥 ReLU]
        ReLU --> Out[F(x) + x]
    end
    
    style Input fill:#e17055
    style Skip fill:#00b894
    style Add fill:#fd79a8
    style Output fill:#74b9ff
```

### DenseNet - Densely Connected Networks:

```mermaid
graph TB
    Input[📥 Input] --> Layer1[🔗 Dense Layer 1]
    
    Input --> Concat1[🔗 Concatenation]
    Layer1 --> Concat1
    Concat1 --> Layer2[🔗 Dense Layer 2]
    
    Input --> Concat2[🔗 Concatenation]
    Layer1 --> Concat2
    Layer2 --> Concat2
    Concat2 --> Layer3[🔗 Dense Layer 3]
    
    Input --> Concat3[🔗 Concatenation]
    Layer1 --> Concat3
    Layer2 --> Concat3
    Layer3 --> Concat3
    Concat3 --> Output[📤 Output]
    
    style Input fill:#e17055
    style Concat1 fill:#fd79a8
    style Concat2 fill:#fd79a8
    style Concat3 fill:#fd79a8
    style Output fill:#00b894
```

## ⚡ Técnicas de Optimización

```mermaid
graph TB
    Optimization[⚡ Optimización]
    
    Optimization --> Optimizers[🎯 Optimizadores]
    Optimization --> Regularization[📏 Regularización]
    Optimization --> Learning[📈 Learning Rate]
    
    Optimizers --> SGD[SGD<br/>Stochastic Gradient Descent]
    Optimizers --> Momentum[🏃 Momentum<br/>SGD with momentum]
    Optimizers --> Adam[🧠 Adam<br/>Adaptive moments]
    Optimizers --> RMSprop[📊 RMSprop<br/>Root mean square]
    Optimizers --> AdaGrad[📈 AdaGrad<br/>Adaptive gradient]
    
    Regularization --> Dropout[🎲 Dropout<br/>Random neuron removal]
    Regularization --> L1[📏 L1 Regularization<br/>Lasso]
    Regularization --> L2[📐 L2 Regularization<br/>Ridge]
    Regularization --> BatchNorm[🔄 Batch Normalization]
    
    Learning --> Constant[📏 Constant Rate]
    Learning --> StepDecay[📉 Step Decay]
    Learning --> Exponential[📊 Exponential Decay]
    Learning --> Cosine[🌊 Cosine Annealing]
    
    style Optimization fill:#6c5ce7
    style Optimizers fill:#74b9ff
    style Regularization fill:#00b894
    style Learning fill:#fd79a8
```

### Proceso de Backpropagation:

```mermaid
flowchart LR
    Forward[➡️ Forward Pass] --> Loss[💔 Cálculo de Pérdida]
    Loss --> Backward[⬅️ Backward Pass]
    Backward --> Gradients[📊 Cálculo de Gradientes]
    Gradients --> Update[🔄 Actualización de Pesos]
    Update --> Forward
    
    subgraph "📊 Chain Rule"
        dL_dw[∂L/∂w] --> dL_da[∂L/∂a]
        dL_da --> da_dz[∂a/∂z]
        da_dz --> dz_dw[∂z/∂w]
    end
    
    style Forward fill:#74b9ff
    style Loss fill:#e84393
    style Backward fill:#00b894
    style Update fill:#fd79a8
```

## 🎯 Aplicaciones Específicas

### Computer Vision:

```mermaid
graph TB
    CV[👁️ Computer Vision]
    
    CV --> Classification[🏷️ Clasificación de Imágenes]
    CV --> Detection[🎯 Detección de Objetos]
    CV --> Segmentation[✂️ Segmentación]
    CV --> Generation[🎨 Generación de Imágenes]
    
    Classification --> ImageNet[📊 ImageNet Classification]
    Classification --> Medical[🏥 Imágenes Médicas]
    Classification --> Satellite[🛰️ Imágenes Satelitales]
    
    Detection --> YOLO[⚡ YOLO - You Only Look Once]
    Detection --> RCNN[🔍 R-CNN Family]
    Detection --> SSD[📦 Single Shot Detector]
    
    Segmentation --> Semantic[🎨 Segmentación Semántica]
    Segmentation --> Instance[🏷️ Segmentación de Instancias]
    Segmentation --> Panoptic[🌐 Segmentación Panóptica]
    
    Generation --> GAN_CV[🎨 GANs para Imágenes]
    Generation --> VAE[🔄 Variational Autoencoders]
    Generation --> Diffusion[🌊 Diffusion Models]
    
    style CV fill:#ff6b6b
    style Classification fill:#74b9ff
    style Detection fill:#00b894
    style Segmentation fill:#fd79a8
    style Generation fill:#e84393
```

### Natural Language Processing:

```mermaid
graph TB
    NLP[💬 Natural Language Processing]
    
    NLP --> Understanding[🧠 Language Understanding]
    NLP --> Generation[✍️ Language Generation]
    NLP --> Translation[🌐 Machine Translation]
    NLP --> QA[❓ Question Answering]
    
    Understanding --> Sentiment[😊 Sentiment Analysis]
    Understanding --> NER[🏷️ Named Entity Recognition]
    Understanding --> Classification[📊 Text Classification]
    
    Generation --> GPT[🤖 GPT Models]
    Generation --> T5[🔄 T5 - Text-to-Text]
    Generation --> BART[📝 BART - Denoising]
    
    Translation --> Transformer[🔄 Transformer Models]
    Translation --> mBERT[🌍 Multilingual BERT]
    Translation --> mT5[🌐 Multilingual T5]
    
    QA --> BERT_QA[🤖 BERT for QA]
    QA --> Reading[📖 Reading Comprehension]
    QA --> Conversational[💬 Conversational AI]
    
    style NLP fill:#00cec9
    style Understanding fill:#74b9ff
    style Generation fill:#fd79a8
    style Translation fill:#00b894
    style QA fill:#e84393
```

## 📊 Métricas de Evaluación

```mermaid
graph TB
    Metrics[📊 Métricas de Evaluación]
    
    Metrics --> CV_Metrics[👁️ Computer Vision]
    Metrics --> NLP_Metrics[💬 NLP]
    Metrics --> General[🎯 Generales]
    
    CV_Metrics --> Accuracy[🎯 Exactitud]
    CV_Metrics --> IoU[📐 Intersection over Union]
    CV_Metrics --> mAP[📊 mean Average Precision]
    CV_Metrics --> FID[🖼️ Fréchet Inception Distance]
    
    NLP_Metrics --> BLEU[📝 BLEU Score]
    NLP_Metrics --> ROUGE[📊 ROUGE Score]
    NLP_Metrics --> Perplexity[🌀 Perplexity]
    NLP_Metrics --> BERTScore[🤖 BERTScore]
    
    General --> Loss[💔 Loss Functions]
    General --> F1[🎯 F1 Score]
    General --> AUC[📈 AUC-ROC]
    General --> Precision[🎯 Precision/Recall]
    
    style Metrics fill:#6c5ce7
    style CV_Metrics fill:#74b9ff
    style NLP_Metrics fill:#00b894
    style General fill:#fd79a8
```

## 🚀 Mejores Prácticas

### Pipeline de Desarrollo:

```mermaid
flowchart TD
    Start([🚀 Inicio]) --> Problem[❓ Definir Problema]
    Problem --> Data[📊 Preparar Datos]
    Data --> Baseline[📊 Modelo Baseline]
    Baseline --> Architecture[🏗️ Diseñar Arquitectura]
    Architecture --> Train[🎯 Entrenamiento]
    Train --> Evaluate[📈 Evaluación]
    Evaluate --> Improve{🔄 ¿Mejorar?}
    Improve -->|Sí| Hyperparams[🎛️ Ajustar Hiperparámetros]
    Hyperparams --> Architecture
    Improve -->|No| Deploy[🚀 Despliegue]
    Deploy --> Monitor[📊 Monitoreo]
    Monitor --> Retrain{🔄 ¿Re-entrenar?}
    Retrain -->|Sí| Data
    Retrain -->|No| Monitor
    
    style Start fill:#00b894
    style Problem fill:#74b9ff
    style Deploy fill:#fd79a8
    style Monitor fill:#e84393
```

### Consideraciones de Performance:

```mermaid
graph TB
    Performance[⚡ Performance]
    
    Performance --> Efficiency[🚀 Eficiencia]
    Performance --> Scalability[📈 Escalabilidad]
    Performance --> Memory[💾 Memoria]
    
    Efficiency --> ModelSize[📏 Tamaño del Modelo]
    Efficiency --> Inference[⏱️ Tiempo de Inferencia]
    Efficiency --> Training[🎯 Tiempo de Entrenamiento]
    
    Scalability --> Distributed[🌐 Entrenamiento Distribuido]
    Scalability --> Parallel[⚡ Paralelización]
    Scalability --> BatchSize[📦 Tamaño de Lote]
    
    Memory --> Gradient[📊 Gradient Checkpointing]
    Memory --> MixedPrecision[🔢 Mixed Precision]
    Memory --> DataLoader[📥 Optimización de Datos]
    
    style Performance fill:#6c5ce7
    style Efficiency fill:#74b9ff
    style Scalability fill:#00b894
    style Memory fill:#fd79a8
```

---

*Esta documentación proporciona una visión completa de las arquitecturas de Deep Learning y sus aplicaciones prácticas* 🧠🚀
