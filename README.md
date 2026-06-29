                                                                                                                                                                                                     
                                    

                             ARTIFICIAL AND HUMAN CREATIVITY:
                        A COMPARATIVE STUDY OF AI-GENERATED
                                         AND HUMAN PAINTINGS


Project Report Submitted in Partial fulfilment of the requirement for the award of Degree of
  
                                      Bachelor of Computer Applications
                                                             (BCA)


                                                          Submitted by
                                                MANJULA M
                                                  Reg. No.: 2314519617

                                                   Under the guidance of
                                                    Mr. Prabhanjan R


                       CENTRE FOR DISTANCE AND ONLINE EDUCATION
                                            MANIPAL UNIVERSITY JAIPUR

                                                             JUNE 2026






BONAFIDE CERTIFICATE

This is to certify that Ms. MANJULA M, a student of Bachelor of Computer Applications (BCA), Registration No. 2314519617, has successfully completed the project titled "Artificial and Human Creativity: A Comparative Study of AI-Generated and Human Paintings" under my supervision as a part of the requirements for the Bachelor of Computer Applications (BCA) program at the Centre for Distance and Online Education, Manipal University Jaipur, during the academic year 2025–2026.
This project report embodies the original work of the student, conducted with due diligence, and adheres to the standards expected by the institution. To the best of my knowledge, this project has not been submitted to any other university or institution for the award of any degree, diploma, or certificate.

Project Guide
Mr. Prabhanjan R

Signature: ______________________
Senior Software Engineer
Smart Controls India Limited
Date: ______________________
Place: _____________________








ACKNOWLEDGEMENT:
I would like to express my sincere gratitude to Manipal University Jaipur for providing me with the opportunity to undertake this project titled "Artificial and Human Creativity: A Comparative Study of AI-Generated and Human Paintings."
I am deeply thankful to my project guide for providing valuable guidance, encouragement, and continuous support throughout the development of this project. Their suggestions and constructive feedback greatly contributed to the successful completion of this research.
I would also like to thank the faculty members of the Department of Computer Applications for their support and motivation during the project work.
Finally, I express my heartfelt gratitude to my family and friends for their constant encouragement and support throughout the course of this project.
Place: Bangalore
Date: 26-06-2026
Name: MANJULA. M
Signature: ______________________
Roll Number: 2314519617
Project Guide: Mr. Prabhanjan R


DECLARATION:
I hereby declare that the project report entitled "Artificial and Human Creativity: A Comparative Study of AI-Generated and Human Paintings" submitted in partial fulfilment of the requirements for the award of the degree of Bachelor of Computer Applications (BCA) is my original work.
The project has been carried out under the guidance of Mr. Prabhanjan R and has not been submitted previously for the award of any degree, diploma, or similar title at any university or institution.
I further declare that all sources of information used in this project have been duly acknowledged through appropriate references.
Place: Bangalore
Date: 26-06-2026
Name: MANJULA.M
Signature: ______________________
Roll Number: 2314519617
Project Guide: Mr. Prabhanjan R


ABSTRACT
Artificial Intelligence has significantly transformed various industries, including creative fields such as digital art and image generation. Recent advancements in deep learning have enabled machines to generate paintings that closely resemble human-created artwork. This project presents a comparative study of AI-generated paintings and human-created paintings using advanced deep learning techniques.
The study employs CycleGAN for artistic image generation and utilizes Convolutional Neural Networks (CNN) and EfficientNet models for image classification. The generated paintings are compared with human-created artwork to evaluate similarities, differences, and classification performance.
Experimental results demonstrate that AI-generated paintings can successfully imitate several artistic characteristics, including texture, color composition, and style patterns. The classification models achieved strong performance in distinguishing between human-created and AI-generated paintings, with EfficientNet outperforming CNN in terms of overall accuracy and feature extraction capability.
The findings highlight the growing role of Artificial Intelligence in creative applications while emphasizing the unique aspects of human creativity such as emotional expression, personal experiences, and cultural influences. The study contributes to the understanding of artificial creativity and its relationship with traditional artistic practices.
Keywords: Artificial Intelligence, Deep Learning, CycleGAN, CNN, EfficientNet, Image Classification, AI-Generated Art, Human Creativity.

LIST OF ABBREVIATIONS:
Abbreviation	Full Form
AI	Artificial Intelligence
GAN	Generative Adversarial Network
CNN	Convolutional Neural Network
CycleGAN	Cycle Consistent Generative Adversarial Network
ANN	Artificial Neural Network
ML	Machine Learning
DL	Deep Learning
GPU	Graphics Processing Unit
TP	True Positive
TN	True Negative
FP	False Positive
FN	False Negative
ReLU	Rectified Linear Unit
API	Application Programming Interface
XAI	Explainable Artificial Intelligence
RGB	Red Green Blue
MBConv	Mobile Inverted Bottleneck Convolution

TABLE OF CONTENTS:
BONAFIDE CERTIFICATE…………………………………………………..…… i
ACKNOWLEDGEMENT ……………………………….………………….…..…. ii
DECLARATION………………………………………………………..………....... iii
ABSTRACT………………………………………………………………………… iv

LIST OF ABBREVIATIONS………………………………………………….……...v
TABLE OF CONTENTS……………………………………………………………. vi

CHAPTER 1 – INTRODUCTION…………………………………………………….9
1.1 Background of the Study………………………………………………………….9
1.2 Problem Statement…………………………………………………………………9
1.3 Objectives of the Study………………………………………………………......9-10
1.4 Research Questions……………………………………………………………….10
1.5 Scope of the Study………………………………………………………………10-11
1.6 Significance of the Study…………………………………………………………11
1.7 Structure of the Study…………………………………………………………… 11


CHAPTER 2 – LITERATURE REVIEW …………………………………………...…12
2.1 Introduction……………………………………………………………..…….……..12
2.2 Artificial Intelligence in Art…………………………………………………...….12-13
2.3 Generative Adversarial Networks………………………………………………...14
2.3.1 Architecture of GAN’s………………………………………………………….14-15
2.3.2 Working of GAN’s……………………………………………………………...15-16
2.3.3 Advantages of GAN’s…………………………………………………………..…16
2.3.4 Limitation of GAN’s……………………………………………………….………16
2.3.5 Application of GAN’s…………………………………………………..……….16-17
2.3.6 Summary………………………………………………………………………..….17
2.4 CycleGAN……………………………………………………………………….…..17
2.4.1 Introduction of CycleGAN……………………………………………………......17
2.4.2 Need for CycleGAN…………………………………………………….………..17
2.4.3 Architecture of CycleGAN……………………………………………………17-18
2.4.4 Cycle Consistency Loss……………………………………………………….18-19
2.4.5 Working Process of CycleGAN………………………………………….……….19
2.4.6 Advantages of CycleGAN………………………………………………………..19
2.4.7 Application of CycleGAN……………………………………………………19-20
2.4.8 Role of CycleGAN in this project…………………………………………… 20
2.4.9 Summary………………………………………………………………………20

2.5 Convolutional Neural Networks………………………………………………....20
2.5.1 Introduction to CNN……………………………………………………….…20
2.5.2 Architecture of CNN………………………………………………………..….21
2.5.3 Convolution Layer……………………………………………………………...21
2.5.4 Activation Function………………………………………………………….21-22
2.5.5 Pooling Layer………………………………………………………………..22-23
2.5.6 Fully Connected Layer…………………………………………………………..23
2.5.7 Working of CNN………………………………………………………………...23
2.5.8 Advantages of CNN……………………………………………………………..23
2.5.9 Application of CNN………………………………………………………………24
2.5.10 Role of CNN in this project……………………………………………………..24
2.5.11 Summary…………………………………………………………………………24
2.6 EfficientNet………………………………………………………………………….24
2.6.1 Introduction of EfficientNet……………………………………………………24-25
2.6.2 Need for EfficientNet………………………………………………………………25
2.6.3 Compound Scaling Method…………………………………………………….25-26
2.6.4 Architecture of EfficientNet……………………………………………………….26
2.6.5 Working of EfficientNet…………………………………………………….……..27
2.6.6 Advantages of EfficientNet………………………………………………………..27
2.6.7 Application of EfficientNet……………………………………………….……27-28
2.6.8 Role of EfficientNet in this project…………………………………….………….28
2.6.9 Summary…………………………………………………………………………..28
2.7 Related Research Studies…………………………………………………………28-29
2.8 Research Gap…………………………………………………………………………30
2.9 Summary……………………………………………………………………………...30


CHAPTER 3 – RESEARCH METHODOLOGY……………………………………….30
3.1 Introduction…………………………………………………………………………...30
3.2 Research Design………………………………………………………………………31
3.3 Dataset Collection…………………………………………………………………….31
3.4 Data Preprocessing………………………………………………………………....31-33
3.5 CycleGAN Model………………………………………………………………….34-36
3.6 CNN Model…………………………………………………………………………36-39
3.7 EfficientNet Model………………………………………………………………….39-42
3.8 Evaluation Metrics……………………………………………………………….….42-44
3.9 Summary……………………………………………………………………………….44


CHAPTER 4 – IMPLEMENTATION………………………………………………………45
4.1 Introduction……………………………………………………………………………..45
4.2 Hardware and Software Requirements………………………………………………45-46
4.3 Development Environment…………………………………………………………...…46
4.4 Dataset Implementation………………………………………………………………46-49
4.5 CycleGAN Implementation……………………………………………………….…49-53
4.6 CNN Implementation………………………………………………………………...53-56
4.7 EfficientNet Implementation…………………………………………………………56-60
4.8 Model Training and Execution……………………………………………………….60-63
4.9 Summary…………………………………………………………………………………63

CHAPTER 5 – RESULTS AND DISCUSSION…………………………………………….64
5.1 CNN Performance Metrics…………………………….…………………………………64
5.2 CycleGAN Generated Paintings………………………………………………………64-65
5.3 CNN Results…………………………………………………………………………..65-66
5.4 EfficientNet Results………………………………………………………………...…66-67
5.5 Model Comparison……………………………………………………………………67-68
5.6 Discussion of Findings………………..………………………………………………68-70
5.7 Summary…………………………………………………………………………………70

CHAPTER 6 – CONCLUSION AND RECOMMENDATIONS……………………………71
6.1 Conclusion………………………………………………………………………………..71
6.2 Recommendations……………………………………………………………………71-72
6.3 Limitations………………………………………………………………………………72
6.4 Future Scope………………………………………………………………………….72-73

REFERENCES………………………………………………………………….……....73-74
APPENDICES…………………………………………………………………………...74-77


CHAPTER 1 – INTRODUCTION
1.1 Background of the Study
Artificial Intelligence has significantly influenced various domains, including healthcare, education, business, and creative arts. Recent developments in deep learning have enabled computers to generate images, music, and artwork that closely resemble human-created content. Among these advancements, Generative Adversarial Networks (GANs) have emerged as powerful models for producing realistic visual outputs.
The growth of AI-generated art has raised important questions regarding creativity, originality, and artistic expression. While human artists create paintings based on emotions, experiences, imagination, and cultural influences, AI systems generate artwork by learning patterns from large datasets. This has created interest in understanding how closely machine-generated paintings resemble human-created paintings and whether artificial creativity can be compared with human creativity.
This study focuses on analyzing and comparing paintings produced by humans and those generated using artificial intelligence techniques. CycleGAN is utilized for image generation and style transformation, while Convolutional Neural Networks (CNN) and EfficientNet models are employed for image classification and feature analysis. The research aims to evaluate similarities, differences, and classification performance between human-created and AI-generated artwork.
1.2 Problem Statement
The rapid growth of Artificial Intelligence has enabled machines to generate artwork that closely resembles human-created paintings. Advanced deep learning models such as Generative Adversarial Networks (GANs) can learn artistic patterns, colors, textures, and styles from large datasets and produce visually appealing paintings. As a result, distinguishing between AI-generated and human-created artwork has become increasingly challenging.
Although AI systems can generate high-quality paintings, questions remain regarding creativity, originality, emotional expression, and artistic intent. Human artists create artwork based on personal experiences, emotions, cultural influences, and imagination, whereas AI systems rely on algorithms and training data. This creates a need to understand the similarities and differences between artificial creativity and human creativity.
The study aims to compare human-created and AI-generated paintings using image generation and classification techniques. It also seeks to evaluate how effectively AI models can imitate artistic styles and whether machine-generated paintings can be distinguished from human artwork using deep learning approaches.
1.3 Objectives of the Study
The primary objectives of this study are:
1.	To analyze the characteristics of human-created and AI-generated paintings.
2.	To generate artistic images using CycleGAN technology.
3.	To classify paintings as human-generated or AI-generated using CNN and EfficientNet models.
4.	To evaluate the performance of different deep learning models in image classification.
5.	To compare artistic features such as color composition, texture, and style in both categories of paintings.
6.	To examine the role of Artificial Intelligence in creative art generation.
7.	To study the ethical and creative implications of AI-generated artwork.
    1.4 Research Questions
        The study is guided by the following research questions:
1.	Can Artificial Intelligence generate paintings that closely resemble human-created artwork?
2.	What visual characteristics differentiate AI-generated paintings from human-created paintings?
3.	Which classification model performs better in distinguishing between human and AI-generated artwork?
4.	How effective is CycleGAN in generating artistic images?
5.	What are the advantages and limitations of AI-generated creativity in the field of visual arts?
6.	How does AI-generated artwork influence traditional concepts of creativity and originality?


1.5 Scope of the Study

The scope of this study is focused on the comparison of human-created paintings and Artificial Intelligence generated paintings. The research examines how AI models can generate artistic images and how effectively machine learning models can classify paintings based on their origin.
The study uses CycleGAN for image generation and transformation, enabling the creation of paintings in different artistic styles. For classification purposes, Convolutional Neural Networks (CNN) and EfficientNet models are utilized to distinguish between human-created and AI-generated artwork.
The research is limited to digital paintings and image datasets used for training and testing the models. The study evaluates visual characteristics, classification accuracy, and the role of AI in creative processes. Broader aspects such as sculpture, music generation, and other forms of artistic expression are beyond the scope of this project.
The findings of this study are intended to provide insights into the capabilities of Artificial Intelligence in the field of visual arts and contribute to the understanding of machine-assisted creativity.
1.6 Significance of the Study
The significance of this study lies in understanding the growing influence of Artificial Intelligence in creative fields. As AI-generated artwork becomes increasingly common, it is important to evaluate its similarities and differences compared to human-created artwork.
This research contributes to the field of computer vision and deep learning by exploring the use of CycleGAN, CNN, and EfficientNet for image generation and classification. The study also provides insights into the effectiveness of machine learning techniques in recognizing artistic patterns and distinguishing between different categories of paintings.
The results of this project can be beneficial to researchers, artists, educators, and technology professionals interested in the intersection of Artificial Intelligence and creativity. Furthermore, the study highlights ethical and practical considerations associated with AI-generated art and its potential impact on traditional artistic practices.
1.7 Structure of the Study
Chapter 1 presents the introduction, background, objectives, research questions, scope, and significance of the study.

Chapter 2 reviews existing literature related to Artificial Intelligence, Generative Adversarial Networks, CycleGAN, Convolutional Neural Networks, and EfficientNet.

Chapter 3 describes the research methodology, dataset preparation, model architecture, and evaluation techniques used in the study.

Chapter 4 explains the implementation process, including image generation and image classification procedures.

Chapter 5 presents the experimental results, performance evaluation, and discussion of findings.

Chapter 6 provides the conclusion, recommendations, limitations, and future scope of the study.




CHAPTER 2 – LITERATURE REVIEW
2.1 Introduction
The rapid development of Artificial Intelligence has transformed the way machines interact with visual data. Deep learning techniques have enabled computers to perform complex tasks such as image recognition, object detection, and artistic content generation. As a result, researchers have increasingly explored the application of AI in creative domains, including painting and digital artwork generation.
Recent advancements in machine learning have led to the development of models capable of generating highly realistic images. Generative Adversarial Networks (GANs) have emerged as one of the most effective techniques for creating synthetic visual content. These models have demonstrated the ability to learn artistic styles and generate images that closely resemble human-created artwork.
This literature review examines the key technologies used in the project, including GANs, CycleGAN, Convolutional Neural Networks, and EfficientNet. It also reviews previous studies related to AI-generated art and image classification, providing a foundation for the current research.
2.2 Artificial Intelligence in Art
Artificial Intelligence (AI) refers to the ability of computer systems to perform tasks that typically require human intelligence, such as learning, reasoning, problem-solving, and decision-making. In recent years, AI has expanded beyond traditional applications and has entered creative fields, including music, literature, design, and visual arts. The integration of AI into artistic domains has created new opportunities for innovation and experimentation.
The use of Artificial Intelligence in art has gained significant attention due to advances in machine learning and deep learning technologies. AI systems can analyze large collections of artworks, learn artistic patterns, and generate new visual content based on the information acquired during training. This capability has enabled machines to create paintings, sketches, digital illustrations, and other forms of artwork that closely resemble those produced by human artists.
One of the major developments in AI-generated art is the introduction of Generative Adversarial Networks (GANs). GANs consist of two neural networks that work together to generate realistic images. These models learn from existing artwork datasets and produce new images that mimic artistic styles, textures, colors, and compositions. As a result, AI-generated paintings have become increasingly sophisticated and visually appealing.
Artificial Intelligence offers several advantages in the field of art. It can assist artists by generating creative ideas, exploring new artistic styles, and automating repetitive design tasks. AI tools can also help create artwork in a shorter period compared to traditional methods. Furthermore, AI enables experimentation with artistic concepts that may be difficult to achieve manually, thereby expanding the possibilities of creative expression.
Despite these advantages, the use of AI in art has generated discussions regarding creativity and originality. Human creativity is often influenced by emotions, experiences, imagination, and cultural background. In contrast, AI systems create artwork based on mathematical models and patterns learned from training data. This difference raises questions about whether machine-generated art can truly be considered creative in the same way as human-created art.
Another important concern is the issue of authorship and ownership. Since AI-generated artwork is produced through algorithms developed by programmers and trained on existing artistic works, determining who owns the final output can be challenging. Ethical considerations related to copyright, intellectual property, and artistic authenticity continue to be widely debated among researchers and artists.
The growing popularity of AI-generated art has also influenced the commercial art market. AI-created paintings have been exhibited in galleries, sold at auctions, and used in various creative industries. These developments demonstrate the increasing acceptance of Artificial Intelligence as a tool for artistic creation while highlighting the evolving relationship between technology and human creativity.
Overall, Artificial Intelligence has become an important component of modern artistic innovation. By combining computational intelligence with creative processes, AI has transformed the way artwork is produced, analyzed, and appreciated. As technology continues to advance, AI is expected to play an increasingly significant role in shaping the future of visual arts and creative expression.

Figure 2.1 Artificial Intelligence in Art Workflow:
 

2.3 Generative Adversarial Networks (GANs)
Generative Adversarial Networks (GANs) are a class of deep learning models introduced by Ian Goodfellow and his research team in 2014. GANs are designed to generate new data samples that closely resemble the training data. They have become one of the most important advancements in Artificial Intelligence, particularly in image generation and computer vision applications.
GANs are widely used to create realistic images, artistic paintings, videos, and other forms of synthetic data. The primary objective of a GAN is to learn the underlying patterns of a dataset and generate new content that appears authentic and visually convincing.


2.3.1 Architecture of GANs
A GAN consists of two neural networks:
1.	Generator Network
2.	Discriminator Network
These two networks compete against each other during the training process.
Generator Network
The Generator is responsible for creating synthetic images from random input data known as noise vectors. The objective of the Generator is to produce images that appear realistic enough to fool the Discriminator.
The Generator continuously improves its output by learning from feedback received during training. As training progresses, the generated images become increasingly realistic and visually similar to real images.
Discriminator Network
The Discriminator acts as a classifier. Its primary task is to determine whether an image is real or generated by the Generator.
The Discriminator receives both real images from the dataset and fake images produced by the Generator. It then attempts to correctly classify each image as real or fake.
As the Generator improves its image generation capabilities, the Discriminator must also improve its ability to distinguish between authentic and synthetic images.
Adversarial Learning Process
GANs operate using an adversarial learning mechanism. During training, the Generator and Discriminator compete with each other.
The Generator attempts to generate realistic images, while the Discriminator attempts to identify whether the images are real or fake. This competitive process continues until the Generator becomes capable of producing highly realistic images that are difficult for the Discriminator to distinguish from real images.
The interaction between these two networks enables GANs to learn complex image patterns and generate high-quality visual content.

Figure 2.2: GAN Architecture
 

2.3.2 Working of GANs
The working process of a GAN can be summarized in the following steps:
Step 1: Random noise is provided as input to the Generator.
Step 2: The Generator converts the noise into a synthetic image.
Step 3: Both real images and generated images are supplied to the Discriminator.
Step 4: The Discriminator evaluates the images and determines whether they are real or fake.
Step 5: The Generator receives feedback regarding its performance and adjusts its parameters to improve image quality.
Step 6: The process is repeated multiple times until satisfactory image generation performance is achieved.
Through repeated iterations, the Generator learns to create increasingly realistic images, while the Discriminator becomes better at detecting synthetic content.

2.3.3 Advantages of GANs
Generative Adversarial Networks offer several advantages:
• Ability to generate highly realistic images.
• Effective learning without requiring labeled datasets.
• Useful for image generation and style transfer tasks.
• Supports data augmentation for machine learning applications.
• Produces high-quality visual content with minimal human intervention.
2.3.4 Limitations of GANs
Despite their advantages, GANs have certain limitations:
• Training can be unstable.
• High computational requirements.
• Difficulty in selecting optimal hyperparameters.
• Risk of generating repetitive outputs.
• Long training duration for large datasets.
2.3.5 Applications of GANs
GANs are widely used in various fields due to their ability to generate realistic data. Some important applications include:
Image Generation
GANs can generate realistic images of people, objects, landscapes, and artistic paintings.
Style Transfer
GANs can transform images from one artistic style to another while preserving image content.
Image Enhancement
GANs improve image quality through noise reduction and super-resolution techniques.
Medical Imaging
GANs assist in generating medical images and improving diagnostic accuracy.
Data Augmentation
GANs create additional training samples to improve machine learning model performance.
Art and Creativity
GANs are extensively used to generate artistic paintings and creative visual content.


2.3.6 Summary
Generative Adversarial Networks represent a significant advancement in Artificial Intelligence and deep learning. Their ability to generate realistic images has transformed multiple industries, including digital art, entertainment, healthcare, and computer vision. In this project, GAN technology serves as the foundation for image generation, enabling the creation of paintings that can be compared with human-created artwork

2.4 CycleGAN
2.4.1 Introduction to CycleGAN
Cycle Generative Adversarial Network (CycleGAN) is an advanced version of Generative Adversarial Networks designed for image-to-image translation tasks. It was introduced by Zhu et al. in 2017 to address the challenge of transforming images from one domain to another without requiring paired training data.
Traditional image translation techniques require corresponding image pairs for training. However, obtaining paired datasets is often difficult and expensive. CycleGAN overcomes this limitation by learning mappings between two image domains using unpaired datasets.
CycleGAN has become widely popular in artistic image generation, style transfer, object transformation, and image enhancement applications. It is capable of converting photographs into paintings, transforming summer scenes into winter landscapes, and applying artistic styles to ordinary images.
2.4.2 Need for CycleGAN
Many image translation tasks lack paired datasets. For example, when converting photographs into paintings, it is difficult to obtain the exact painted version of every photograph.
CycleGAN solves this problem by learning relationships between two independent image domains. Instead of relying on paired examples, it learns how images from one domain can be translated into another while preserving important visual information.
This capability makes CycleGAN highly suitable for artistic image generation and style transformation tasks.
2.4.3 Architecture of CycleGAN
The CycleGAN architecture consists of:
• Two Generators
• Two Discriminators
The first Generator transforms images from Domain A to Domain B.
The second Generator transforms images from Domain B to Domain A.
Similarly, each Discriminator evaluates whether the generated images are real or fake within their respective domains.
The interaction between these generators and discriminators enables CycleGAN to learn image transformations effectively.

Figure 2.3 CycleGAN Architecture
 
2.4.4 Cycle Consistency Loss
One of the key innovations of CycleGAN is the introduction of Cycle Consistency Loss.
The main objective of this loss function is to ensure that important information from the original image is preserved during the translation process.
For example, if an image from Domain A is converted into Domain B and then converted back to Domain A, the final image should closely resemble the original image.
This process helps the model maintain image structure, content, and important visual features during translation.
Cycle Consistency Loss improves the stability of training and produces more realistic image transformations.


2.4.5 Working Process of CycleGAN
The working process of CycleGAN involves the following steps:
Step 1: Images from Domain A and Domain B are collected.
Step 2: Generator G converts Domain A images into Domain B images.
Step 3: Discriminator B evaluates the generated images.
Step 4: Generator F converts Domain B images back into Domain A images.
Step 5: Cycle Consistency Loss is calculated.
Step 6: Model parameters are updated through backpropagation.
Step 7: The process continues until realistic image translations are achieved.
Through repeated training iterations, the model learns to generate visually convincing images while preserving essential image characteristics.
2.4.6 Advantages of CycleGAN
CycleGAN provides several advantages in image generation and style transfer tasks:
• Does not require paired datasets.
• Produces realistic image transformations.
• Preserves image content during translation.
• Effective for artistic style transfer.
• Supports various image-to-image translation applications.
• Reduces the need for manual data labeling.
2.4.7 Applications of CycleGAN
CycleGAN is widely used in several domains:
Artistic Style Transfer
Converting photographs into artistic paintings such as Monet, Van Gogh, or Picasso styles.
Image Enhancement
Improving image quality and visual appearance.
Medical Imaging
Transforming medical scans between different imaging modalities.
Object Transformation
Converting objects from one category to another.

Creative Art Generation
Generating new artistic images using learned styles and patterns

2.4.8 Role of CycleGAN in This Project
In this project, CycleGAN is used to generate artistic paintings from image datasets. The model learns artistic styles and creates visually appealing images that resemble human-created artwork. These generated paintings are later analyzed and classified using CNN and EfficientNet models.
The use of CycleGAN enables the comparison between machine-generated paintings and human-created paintings, forming the foundation of this research study.
2.4.9 Summary
CycleGAN is a powerful deep learning model designed for image-to-image translation without requiring paired datasets. Its ability to preserve image content while applying artistic transformations makes it highly suitable for creative applications. In this project, CycleGAN plays a critical role in generating AI-based paintings that are subsequently compared with human artwork to evaluate artificial creativity.
2.5 Convolutional Neural Networks (CNN)
2.5.1 Introduction to CNN
Convolutional Neural Networks (CNNs) are a specialized type of deep learning model primarily used for image processing and computer vision tasks. CNNs are designed to automatically learn important features from images without requiring manual feature extraction. Due to their ability to identify patterns, shapes, textures, and objects within images, CNNs have become one of the most widely used techniques in image classification and recognition applications.
CNNs are inspired by the structure of the human visual system. They process images through multiple layers, enabling the model to learn simple features such as edges and colors in the initial layers and more complex features such as shapes and objects in deeper layers.
CNNs have achieved remarkable success in various applications, including facial recognition, medical image analysis, autonomous vehicles, object detection, and image classification.

2.5.2 Architecture of CNN
A typical CNN consists of several layers that work together to extract features and classify images. The main components of a CNN architecture are:
• Input Layer
• Convolution Layer
• Activation Layer
• Pooling Layer
• Fully Connected Layer
• Output Layer
Each layer performs a specific function in processing image data and improving classification accuracy.

2.5.3 Convolution Layer
The Convolution Layer is the most important component of a CNN. It applies filters or kernels to the input image to extract important features such as edges, textures, shapes, and patterns.
During the convolution process, the filter moves across the image and performs mathematical operations to generate feature maps. These feature maps help the network identify significant visual information present in the image.
The convolution layer reduces the need for manual feature engineering by automatically learning relevant image features during training.
2.5.4 Activation Function
After convolution, an activation function is applied to introduce non-linearity into the model. The most commonly used activation function in CNNs is the Rectified Linear Unit (ReLU).
The ReLU function converts negative values into zero while retaining positive values. This improves learning efficiency and allows the network to model complex relationships within image data.
ReLU Function:
f(x) = max(0,x)
The use of activation functions enhances the ability of CNNs to solve complex image classification problems.





Figure 2.4 CNN Architecture
 
2.5.5 Pooling Layer
The Pooling Layer is responsible for reducing the dimensionality of feature maps generated by the convolution layer. It helps decrease computational complexity while retaining the most important information.
The most commonly used pooling technique is Max Pooling. In Max Pooling, the maximum value from a selected region of the feature map is retained while other values are discarded.
Pooling offers several benefits:
• Reduces computational requirements.
• Minimizes overfitting.
• Improves model efficiency.
• Preserves important image features.
By reducing the size of feature maps, pooling enables faster training and better generalization performance.
2.5.6 Fully Connected Layer
The Fully Connected Layer appears near the end of the CNN architecture. It receives extracted features from previous layers and performs classification tasks.
In this layer, every neuron is connected to all neurons in the subsequent layer. The fully connected layer combines the learned features and determines the probability of an image belonging to a specific class.
For image classification tasks, the final output layer usually uses the Softmax activation function to generate probability scores for each category.
2.5.7 Working of CNN
The working process of a CNN can be summarized as follows:
Step 1: Input images are provided to the network.
Step 2: Convolution layers extract image features.
Step 3: Activation functions introduce non-linearity.
Step 4: Pooling layers reduce feature dimensions.
Step 5: Fully connected layers perform classification.
Step 6: The output layer predicts the image category.
Through repeated training, CNNs learn increasingly complex image patterns and improve classification performance.
2.5.8 Advantages of CNN
Convolutional Neural Networks provide several advantages for image processing tasks:
• Automatic feature extraction.
• High accuracy in image classification.
• Reduced requirement for manual feature engineering.
• Ability to learn complex image patterns.
• Effective handling of large image datasets.
• Robust performance in computer vision applications.




2.5.9 Applications of CNN
CNNs are widely used in numerous fields, including:

Image Classification
Identifying and categorizing images into predefined classes.
Object Detection
Detecting objects within images and videos.
Facial Recognition
Recognizing and verifying human faces.
Medical Imaging
Detecting diseases from X-rays, MRI scans, and CT images.
Autonomous Vehicles
Identifying roads, vehicles, pedestrians, and traffic signs.
Art and Image Analysis
Analyzing paintings and visual artwork for classification and pattern recognition.
2.5.10 Role of CNN in This Project
In this project, CNN is used to classify paintings as either human-created or AI-generated. The model extracts visual features such as color patterns, textures, and artistic elements from the images.
After training on the painting dataset, CNN learns distinguishing characteristics between human and machine-generated artwork. The classification results obtained from CNN are later compared with those produced by EfficientNet to evaluate performance and accuracy.
2.5.11 Summary
Convolutional Neural Networks are powerful deep learning models designed for image analysis and classification tasks. Their ability to automatically extract meaningful features makes them highly effective for computer vision applications. In this project, CNN plays a significant role in identifying and classifying paintings, enabling the comparison between human creativity and AI-generated creativity.
2.6 EfficientNet
2.6.1 Introduction to EfficientNet
EfficientNet is a family of deep learning models developed by Google researchers in 2019 for image classification tasks. It was introduced to overcome the limitations of traditional Convolutional Neural Networks by providing better accuracy while using fewer computational resources.
Traditional CNN architectures often improve performance by increasing network depth, width, or image resolution individually. However, this approach may lead to increased computational cost and inefficient resource utilization. EfficientNet addresses this issue through a technique called compound scaling, which balances all three dimensions simultaneously.
EfficientNet has demonstrated excellent performance in various image classification benchmarks and has become one of the most widely used deep learning architectures in computer vision applications.


2.6.2 Need for EfficientNet
As image datasets become larger and more complex, there is a growing need for models that can achieve high accuracy while maintaining computational efficiency.
Traditional deep learning models often require large numbers of parameters and extensive computational resources. EfficientNet was designed to provide:
• Higher classification accuracy.
• Reduced computational complexity.
• Faster training and inference.
• Better resource utilization.
These advantages make EfficientNet suitable for both research and real-world applications.
2.6.3 Compound Scaling Method
One of the most important innovations of EfficientNet is the Compound Scaling Method.
Instead of scaling only one dimension of the network, EfficientNet simultaneously scales:
• Network Depth
• Network Width
• Image Resolution
This balanced scaling strategy improves model performance while maintaining computational efficiency.
The compound scaling method enables EfficientNet to achieve superior results compared to many traditional CNN architectures with fewer parameters.





Figure 2.5 EfficientNet Scaling Strategy
 
2.6.4 Architecture of EfficientNet
The EfficientNet architecture is built upon a baseline network known as EfficientNet-B0. Additional variants such as EfficientNet-B1, B2, B3, B4, B5, B6, and B7 are created using the compound scaling approach.
The architecture primarily consists of:
• Convolution Layers
• Mobile Inverted Bottleneck Convolution (MBConv) Blocks
• Batch Normalization Layers
• Activation Functions
• Fully Connected Layers
MBConv blocks help reduce computational cost while maintaining strong feature extraction capabilities. This architecture allows EfficientNet to learn rich image representations with improved efficiency.



2.6.5 Working of EfficientNet
The working process of EfficientNet involves the following steps:
Step 1: Input images are resized and preprocessed.
Step 2: Images pass through multiple convolutional layers.
Step 3: MBConv blocks extract important image features.
Step 4: Feature maps are processed through activation and normalization layers.
Step 5: Extracted features are passed to fully connected layers.
Step 6: The final classification output is generated.
Through training, EfficientNet learns complex visual patterns and develops the ability to classify images with high accuracy.
2.6.6 Advantages of EfficientNet
EfficientNet offers several advantages compared to traditional CNN architectures:
• Higher classification accuracy.
• Fewer model parameters.
• Lower computational requirements.
• Faster training and inference.
• Better scalability.
• Improved feature extraction capabilities.
These advantages have made EfficientNet a preferred choice for image classification tasks.
2.6.7 Applications of EfficientNet
EfficientNet is widely used in various computer vision applications, including:
Image Classification
Classifying images into predefined categories with high accuracy.
Medical Imaging
Detecting diseases and abnormalities from medical scans and X-ray images.
Facial Recognition
Identifying and verifying individuals through facial features.
Object Detection
Recognizing and locating objects within images and videos.
Agriculture
Identifying plant diseases and crop conditions using image analysis.
Artwork Classification
Analyzing and classifying artistic images based on visual features.
2.6.8 Role of EfficientNet in This Project
In this project, EfficientNet is used to classify paintings as either human-created or AI-generated. The model extracts advanced visual features such as texture, color distribution, artistic patterns, and image structures.
The performance of EfficientNet is compared with the Simple CNN model to determine which architecture provides better classification accuracy. Due to its efficient architecture and powerful feature extraction capabilities, EfficientNet is expected to achieve superior performance in distinguishing between human-generated and machine-generated paintings.
The classification results obtained from EfficientNet contribute significantly to evaluating the effectiveness of Artificial Intelligence in recognizing artistic characteristics.
2.6.9 Summary
EfficientNet is a highly efficient and accurate deep learning architecture designed for image classification tasks. Its compound scaling approach enables better performance while minimizing computational requirements. In this project, EfficientNet serves as an advanced classification model for analyzing paintings and comparing human creativity with AI-generated creativity. The results obtained from EfficientNet help assess the effectiveness of deep learning techniques in artistic image classification.
2.7 Related Research Studies
Several researchers have explored the application of Artificial Intelligence, Generative Adversarial Networks, and Deep Learning techniques in image generation and classification. These studies provide a strong foundation for understanding the capabilities of AI in creative domains.
Table 2.1 Previous Research Studies
Author(s)	Year	Technique Used	Key Findings
Goodfellow et al.	2014	GAN	Introduced Generative Adversarial Networks for realistic data generation.
Radford et al.	2015	DCGAN	Improved image generation using deep convolutional architectures.
Zhu et al.	2017	CycleGAN	Developed image-to-image translation without paired datasets.
He et al.	2016	ResNet	Introduced deep residual learning for image recognition tasks.
Karras et al.	2019	StyleGAN	Produced highly realistic and high-quality synthetic images.
Tan and Le	2019	EfficientNet	Achieved superior classification performance using compound scaling.
Frid-Adar et al.	2018	GAN	Improved medical image classification through data augmentation.
Choi et al.	2018	StarGAN	Enabled multi-domain image-to-image translation using a single model.
Liu et al.	2020	CNN	Demonstrated strong image classification capabilities using deep CNN architectures.
Ramesh et al.	2021	DALL-E	Generated images directly from textual descriptions using deep learning models.
Analysis of Previous Studies
Goodfellow et al. introduced Generative Adversarial Networks, which revolutionized image generation by allowing two neural networks to compete during training. This approach significantly improved the realism of generated images and laid the foundation for many subsequent GAN architectures.
Radford et al. proposed Deep Convolutional Generative Adversarial Networks (DCGANs), which incorporated convolutional layers into GAN architectures. Their work improved image quality and training stability, making GANs more practical for image generation tasks.
Zhu et al. developed CycleGAN, a powerful image-to-image translation model capable of learning mappings between two image domains without requiring paired training datasets. This innovation made style transfer and artistic image generation more accessible.
Karras et al. introduced StyleGAN, which improved image quality by allowing greater control over generated image features. StyleGAN became widely recognized for producing highly realistic synthetic faces and artistic content.
Tan and Le proposed EfficientNet, which introduced a compound scaling approach to improve image classification performance while reducing computational complexity. EfficientNet achieved state-of-the-art results across several image recognition benchmarks.
Recent studies have also explored the role of Artificial Intelligence in creative applications, including artwork generation, style transfer, and visual content creation. These studies demonstrate the growing ability of AI systems to imitate artistic styles and generate visually appealing images.


2.8 Research Gap
Although several studies have explored image generation using GANs and image classification using CNNs and EfficientNet, limited research has focused on comparing AI-generated paintings with human-created paintings using a combined approach involving CycleGAN, CNN, and EfficientNet.

Many previous studies concentrate either on image generation or image classification independently. There remains a need to investigate how effectively AI-generated paintings resemble human artwork and how accurately deep learning models can distinguish between them.

This research attempts to bridge this gap by integrating image generation and classification techniques to analyze the relationship between artificial creativity and human creativity.
2.9 Summary
This chapter reviewed the existing literature related to Artificial Intelligence, Generative Adversarial Networks, CycleGAN, Convolutional Neural Networks, and EfficientNet. Previous studies have demonstrated the effectiveness of deep learning techniques in image generation and classification tasks. The literature also highlighted the growing role of Artificial Intelligence in creative fields such as digital art and visual content generation.

The identified research gap emphasizes the need for a comparative study between AI-generated and human-created paintings. Based on the findings from previous research, the next chapter presents the research methodology adopted for this project.

CHAPTER 3 – RESEARCH METHODOLOGY
3.1 Introduction
Research methodology refers to the systematic approach used to conduct research and achieve the objectives of a study. It describes the methods, techniques, and procedures adopted for data collection, data processing, model development, and performance evaluation.
The primary objective of this project is to compare AI-generated paintings with human-created paintings using deep learning techniques. The methodology consists of two major phases. The first phase focuses on generating artistic images using CycleGAN, while the second phase involves classifying paintings using Convolutional Neural Networks (CNN) and EfficientNet models.
The methodology also includes dataset preparation, image preprocessing, model training, testing, and performance evaluation. The overall approach enables a detailed analysis of artificial creativity and human creativity through image generation and classification techniques.

3.2 Research Design
The study follows an experimental research design. Experimental research is suitable because it allows the implementation and evaluation of deep learning models under controlled conditions.
The project consists of two stages:
1.	Image Generation Stage
2.	Image Classification Stage
In the image generation stage, CycleGAN is used to transform photographs into artistic paintings. In the image classification stage, CNN and EfficientNet models are trained to classify images as either human-created or AI-generated paintings.
The results obtained from both models are compared to evaluate their effectiveness in image classification and artistic analysis.

3.3 Dataset Collection
The dataset used in this project consists of human-created paintings and images used for AI-based artistic generation. The dataset was collected from publicly available image repositories and machine learning datasets.
The dataset contains images belonging to different artistic styles and categories. These images serve as input for the CycleGAN model and are also used for training and testing the classification models.
The collected dataset was divided into three subsets:
• Training Dataset
• Validation Dataset
• Testing Dataset
The training dataset was used for model learning, the validation dataset was used for parameter tuning, and the testing dataset was used for final performance evaluation.
3.4 Data Preprocessing
Data preprocessing is a crucial step in any machine learning and deep learning project. Raw image datasets often contain images with different sizes, resolutions, formats, and quality levels. Such inconsistencies can negatively impact model performance and training efficiency. Therefore, preprocessing is performed to prepare the dataset for effective model training and evaluation.
In this project, the collected images were preprocessed before being used for image generation and classification tasks. The preprocessing stage ensured that all images followed a consistent format suitable for CycleGAN, CNN, and EfficientNet models.

Image Resizing
The images in the dataset originally had different dimensions. To maintain consistency and reduce computational complexity, all images were resized to a fixed resolution before training. Image resizing ensures that the neural networks receive input images of uniform size, improving training stability and performance.
Image Normalization
Normalization was applied to scale pixel values into a standardized range. Pixel values in digital images generally range from 0 to 255. These values were normalized to a smaller range to improve model convergence and training efficiency. Normalization helps deep learning models learn faster and reduces the chances of unstable training.
Data Augmentation
Data augmentation techniques were applied to increase dataset diversity and improve model generalization. These techniques artificially generate new training samples by modifying existing images.

The augmentation methods used include:
• Horizontal flipping
• Vertical flipping
• Rotation
• Zooming
• Cropping
• Brightness adjustment
Data augmentation helps prevent overfitting and enables the models to learn more robust image features.
Dataset Splitting
After preprocessing, the dataset was divided into three subsets:
• Training Set
• Validation Set
• Testing Set
The training set was used to train the deep learning models. The validation set was used to monitor model performance and tune hyperparameters. The testing set was reserved for final performance evaluation and comparison.


Noise Reduction
Some images may contain noise or unwanted visual distortions. Basic preprocessing techniques were used to improve image quality and remove unnecessary artifacts. Cleaner images enable better feature extraction and improve classification accuracy.
Importance of Data Preprocessing
Data preprocessing improves the overall quality of the dataset and enhances model performance. It ensures consistency across images, reduces computational requirements, and helps deep learning models extract meaningful features effectively. Proper preprocessing is essential for achieving reliable and accurate results in image generation and classification tasks.
The pre-processed dataset was then used for image generation using CycleGAN and image classification using CNN and EfficientNet models.

Figure 3.1 Data Preprocessing Workflow
 
3.5 CycleGAN Model
Cycle Generative Adversarial Network (CycleGAN) is a deep learning model used for image-to-image translation tasks. It enables the transformation of images from one domain to another without requiring paired training datasets. In this project, CycleGAN is used to generate artistic paintings from photographs and compare them with human-created artwork.
The main advantage of CycleGAN is its ability to learn relationships between two image domains while preserving important visual information. This makes it highly suitable for artistic style transfer and creative image generation tasks.

Architecture of CycleGAN
The CycleGAN architecture consists of four major components:
• Generator G
• Generator F
• Discriminator A
• Discriminator B
Generator G transforms images from Domain A to Domain B, while Generator F transforms images from Domain B back to Domain A. The discriminators evaluate whether the generated images are real or artificially generated.
The interaction between these components allows the model to learn realistic image transformations.
Working Principle
The CycleGAN model learns image translation through a cyclic process.
Initially, an image from Domain A is provided to Generator G, which converts it into an image belonging to Domain B. The generated image is then passed through Generator F to reconstruct the original image.
The reconstructed image is compared with the original image to calculate reconstruction error. This process helps preserve image content and structure while applying style transformations.
The model continuously updates its parameters through multiple training iterations until realistic image generation is achieved.
Cycle Consistency Loss
Cycle Consistency Loss is one of the most important features of CycleGAN. It ensures that the translated image retains the essential content of the original image.
For example, if an image is converted from Domain A to Domain B and then converted back to Domain A, the resulting image should closely resemble the original image. This constraint helps the model preserve image structure and improve translation quality.
Cycle Consistency Loss reduces information loss during image transformation and enhances the realism of generated images.
Training Process
The CycleGAN model was trained using preprocessed image datasets containing artistic images and photographs. During training:
• Images were loaded and normalized.
• Generators produced translated images.
• Discriminators evaluated image authenticity.
• Cycle Consistency Loss was calculated.
• Model parameters were updated through backpropagation.
The training process continued for multiple epochs until the generated images achieved satisfactory visual quality.
Generated Outputs
After successful training, CycleGAN was able to generate artistic images that closely resembled human-created paintings. The generated images exhibited artistic styles, textures, and color patterns learned from the training dataset.
These generated paintings were later used for comparative analysis and image classification using CNN and EfficientNet models.
Advantages of CycleGAN
CycleGAN offers several advantages for image generation tasks:
• Does not require paired datasets.
• Produces realistic image transformations.
• Preserves image content and structure.
• Suitable for artistic style transfer.
• Effective for creative image generation applications.
Role of CycleGAN in This Project
In this project, CycleGAN serves as the primary image generation model. It is responsible for creating AI-generated paintings that can be compared with human-created artwork.
The generated paintings provide the basis for evaluating artificial creativity and analyzing the similarities and differences between machine-generated and human-generated artistic content.
The outputs generated by CycleGAN are further processed and classified using CNN and EfficientNet models to assess classification performance and artistic characteristics.


Summary
CycleGAN is a powerful image translation model that enables artistic image generation without requiring paired datasets. Its ability to preserve image structure while applying style transformations makes it highly effective for creative applications. In this project, CycleGAN plays a central role in generating AI-based paintings and supporting the comparative analysis between human and machine-generated artwork.
3.6 CNN Model
Convolutional Neural Network (CNN) is a deep learning architecture specifically designed for image processing and classification tasks. CNNs are highly effective in identifying patterns, textures, shapes, and visual features within images. In this project, CNN is used to classify paintings as either human-created or AI-generated.
The CNN model automatically extracts important image features without requiring manual feature engineering. This capability makes CNN one of the most widely used techniques in computer vision applications.

CNN Architecture
The CNN architecture used in this project consists of several layers that work together to perform image classification. The main layers include:
• Input Layer
• Convolution Layer
• Activation Layer (ReLU)
• Pooling Layer
• Fully Connected Layer
• Output Layer
Each layer performs a specific task in processing image information and improving classification accuracy.
Input Layer
The input layer receives the preprocessed images from the dataset. Before being fed into the CNN model, all images are resized and normalized to maintain consistency across the dataset.
The input images contain visual information such as colors, textures, patterns, and artistic features that are used during classification.
Convolution Layer
The convolution layer is responsible for extracting important features from the input images. It applies multiple filters or kernels across the image to detect patterns such as edges, textures, shapes, and color variations.
The output of the convolution operation is called a feature map. These feature maps help the model identify important visual characteristics that distinguish AI-generated paintings from human-created artwork.
Activation Function
After convolution, the Rectified Linear Unit (ReLU) activation function is applied. ReLU introduces non-linearity into the model, allowing it to learn complex image patterns.
The ReLU function converts negative values to zero while retaining positive values. This improves learning efficiency and accelerates model convergence during training.
Figure 3.3 CNN Classification Workflow
 
Pooling Layer
The pooling layer reduces the dimensions of the feature maps generated by the convolution layer. This reduction decreases computational complexity and helps prevent overfitting.
Max Pooling is commonly used in CNN architectures. It selects the maximum value from a small region of the feature map and retains only the most important information.
Pooling improves model efficiency while preserving significant image features.
Fully Connected Layer
The fully connected layer combines the extracted features and performs the final classification process. Every neuron in this layer is connected to neurons in the subsequent layer.
The fully connected layer learns relationships between extracted image features and classification labels. It helps determine whether a painting belongs to the human-created or AI-generated category.
Output Layer
The output layer generates the final prediction. In this project, the output layer classifies images into two categories:
• Human-Created Painting
• AI-Generated Painting
The Softmax activation function is used to calculate the probability of each class and produce the final classification result.
CNN Training Process
The CNN model was trained using the preprocessed painting dataset. The training process involved the following steps:
1.	Loading and preprocessing the image dataset.
2.	Splitting the dataset into training, validation, and testing sets.
3.	Building the CNN architecture.
4.	Training the model using labeled images.
5.	Evaluating model performance using validation data.
6.	Testing the model using unseen images.
During training, the CNN model learned to recognize visual patterns and artistic characteristics present in both human-created and AI-generated paintings.

Advantages of CNN
CNN provides several advantages for image classification tasks:
• Automatic feature extraction.
• High classification accuracy.
• Reduced requirement for manual feature engineering.
• Efficient handling of large image datasets.
• Strong performance in computer vision applications.



Role of CNN in This Project
In this project, CNN is used as the first classification model to distinguish between human-created and AI-generated paintings. The model learns visual characteristics such as color distribution, textures, brushstroke patterns, and artistic features.
The classification results obtained from CNN are later compared with EfficientNet results to determine which model provides superior performance.
Summary
Convolutional Neural Networks are powerful deep learning models capable of automatically extracting meaningful image features and performing accurate classification. In this project, CNN plays an important role in analyzing paintings and identifying whether they are created by humans or generated by Artificial Intelligence.

3.7 EfficientNet Model
EfficientNet is a state-of-the-art deep learning architecture developed for image classification tasks. It was introduced by Google researchers to improve classification accuracy while reducing computational complexity. EfficientNet achieves better performance by efficiently scaling the network's depth, width, and input image resolution.
In this project, EfficientNet is used as an advanced image classification model to distinguish between human-created paintings and AI-generated paintings. The performance of EfficientNet is compared with the CNN model to evaluate classification effectiveness.
EfficientNet Architecture
EfficientNet is based on a baseline architecture known as EfficientNet-B0. Higher variants such as EfficientNet-B1, B2, B3, B4, B5, B6, and B7 are developed using a compound scaling technique.
The architecture consists of:
• Input Layer
• Convolution Layers
• MBConv (Mobile Inverted Bottleneck Convolution) Blocks
• Batch Normalization Layers
• Activation Functions
• Global Average Pooling Layer
• Fully Connected Layer
• Output Layer
These components work together to extract meaningful image features and perform classification efficiently.
Compound Scaling Method
Traditional deep learning models often improve performance by increasing only one network dimension, such as depth or width. EfficientNet introduces a compound scaling method that balances three important dimensions simultaneously:
• Network Depth
• Network Width
• Image Resolution
By scaling all three dimensions together, EfficientNet achieves better accuracy while maintaining computational efficiency. This balanced approach allows the model to learn richer image representations without significantly increasing processing requirements.
Feature Extraction Process
EfficientNet automatically extracts important visual features from images through multiple convolutional layers and MBConv blocks. These layers identify patterns such as textures, colors, shapes, and artistic structures present in paintings.
As the image passes through deeper layers of the network, increasingly complex features are learned. This enables EfficientNet to distinguish subtle differences between AI-generated artwork and human-created paintings.
Figure 3.4 EfficientNet Workflow
 
EfficientNet Training Process
The EfficientNet model was trained using the preprocessed dataset of paintings. The training process involved the following steps:
1.	Loading and preprocessing image data.
2.	Splitting the dataset into training, validation, and testing sets.
3.	Initializing the EfficientNet architecture.
4.	Training the model using labeled images.
5.	Monitoring validation performance during training.
6.	Testing the model on unseen images.
The model learned visual characteristics and artistic features from the dataset and gradually improved its classification performance through multiple training epochs.

Classification Process
After training, EfficientNet was used to classify images into two categories:
• Human-Created Paintings
• AI-Generated Paintings
The model generated probability scores for each category and assigned the image to the class with the highest probability. The classification results were then compared with those obtained from the CNN model.
Advantages of EfficientNet
EfficientNet offers several advantages:
• Higher classification accuracy.
• Lower computational requirements.
• Better feature extraction capabilities.
• Reduced number of parameters.
• Faster training and inference.
• Improved scalability for large datasets.
These advantages make EfficientNet one of the most effective deep learning architectures for image classification tasks.
Comparison with CNN
Although both CNN and EfficientNet are used for image classification, EfficientNet provides several improvements over traditional CNN architectures.
EfficientNet utilizes compound scaling to optimize model performance, whereas conventional CNN models generally rely on manually designed architectures. EfficientNet can achieve higher accuracy with fewer parameters and lower computational cost.
As a result, EfficientNet is expected to perform better in distinguishing between human-created and AI-generated paintings.

Role of EfficientNet in This Project
EfficientNet serves as the advanced classification model in this study. It analyzes artistic images and identifies distinguishing characteristics between machine-generated and human-created artwork.
The classification results obtained from EfficientNet are compared with CNN results to determine the most effective model for painting classification. The findings contribute to understanding how Artificial Intelligence can recognize artistic features and evaluate creative content.
Summary
EfficientNet is a powerful and efficient deep learning architecture designed for image classification. Its compound scaling approach enables superior performance while maintaining computational efficiency. In this project, EfficientNet plays a crucial role in classifying paintings and comparing human creativity with AI-generated creativity. The model's performance helps assess the effectiveness of advanced deep learning techniques in artistic image analysis.
3.8 Evaluation Metrics
Evaluation metrics are used to measure the effectiveness and performance of machine learning models. In this project, the performance of CNN and EfficientNet models was evaluated using various classification metrics. These metrics help determine how accurately the models classify paintings as either human-created or AI-generated.
The evaluation process was carried out using the testing dataset, which contained images that were not used during model training. The following metrics were used to assess model performance.
Accuracy
Accuracy is the ratio of correctly classified images to the total number of images in the dataset. It provides an overall measure of model performance.
Accuracy is calculated using the following formula:
Accuracy = (TP + TN) / (TP + TN + FP + FN)
Where:
• TP = True Positives
• TN = True Negatives
• FP = False Positives
• FN = False Negatives
A higher accuracy value indicates better classification performance.


Precision
Precision measures the proportion of correctly predicted positive samples among all samples predicted as positive.
Precision is calculated as:
Precision = TP / (TP + FP)
Precision is useful when the cost of false positive predictions is high. A high precision value indicates that the model makes fewer incorrect positive predictions.
Recall
Recall measures the ability of the model to correctly identify positive samples from all actual positive samples.
Recall is calculated as:
Recall = TP / (TP + FN)
A high recall value indicates that the model successfully identifies most of the positive samples present in the dataset.
F1-Score
F1-Score is the harmonic mean of Precision and Recall. It provides a balanced measure of model performance when both precision and recall are important.
F1-Score is calculated as:
F1-Score = 2 × (Precision × Recall) / (Precision + Recall)
The F1-Score is particularly useful when dealing with imbalanced datasets.
Confusion Matrix
A Confusion Matrix is a tabular representation of classification results. It provides detailed information about the performance of a classification model by comparing predicted values with actual values.
The confusion matrix consists of four components:
• True Positive (TP): Correctly predicted positive samples.
• True Negative (TN): Correctly predicted negative samples.
• False Positive (FP): Incorrectly predicted positive samples.
• False Negative (FN): Incorrectly predicted negative samples.
Table 3.1 Example Confusion Matrix

Actual / Predicted	Positive	Negative
Positive	TP	FN
Negative	FP	TN
The confusion matrix helps identify the strengths and weaknesses of a classification model and provides insights into prediction errors.

Model Comparison
The classification performance of CNN and EfficientNet models was compared using the evaluation metrics described above. Accuracy, Precision, Recall, and F1-Score were calculated for both models, and the results were analyzed to determine the most effective approach for painting classification.
The model achieving higher performance across these metrics was considered more suitable for distinguishing between human-created and AI-generated paintings.
Importance of Evaluation Metrics
Evaluation metrics play a crucial role in assessing the reliability and effectiveness of machine learning models. They provide quantitative measures that help compare different classification techniques and identify areas for improvement.
In this project, evaluation metrics enable a comprehensive comparison between CNN and EfficientNet models. The results obtained through these metrics help determine which model performs better in recognizing artistic features and classifying paintings accurately.
3.9 Summary
This section presented the evaluation metrics used to assess the performance of the classification models. Accuracy, Precision, Recall, F1-Score, and Confusion Matrix analysis were employed to evaluate CNN and EfficientNet. These metrics provide a detailed understanding of model performance and support the comparative analysis conducted in this study.





CHAPTER 4 – IMPLEMENTATION
4.1 Introduction
This chapter presents the implementation details of the proposed system for comparing AI-generated paintings and human-created paintings. The implementation phase involves dataset preparation, image preprocessing, artistic image generation using CycleGAN, and image classification using CNN and EfficientNet models.
The project was developed using Python and various deep learning libraries. The implementation process includes data collection, model development, model training, testing, and performance evaluation. The generated results are analyzed to understand the effectiveness of Artificial Intelligence in artistic image generation and classification.
The objective of the implementation phase is to create a complete framework capable of generating artistic paintings and accurately classifying images as either human-created or AI-generated artwork.
4.2 Hardware and Software Requirements
The implementation of the project requires both hardware and software resources to support model development and training.
Hardware Requirements
Component	Specification
Processor	Intel Core i5 / i7 or equivalent
RAM	8 GB or Higher
Storage	256 GB or Higher
GPU	NVIDIA GPU (Optional)
Operating System	Windows 10/11
Software Requirements
Software	Purpose
Python	Programming Language
Jupyter Notebook / Google Colab	Development Environment
TensorFlow	Deep Learning Framework
Keras	Neural Network Development
NumPy	Numerical Computation
Pandas	Data Processing
OpenCV	Image Processing
Matplotlib	Visualization
Scikit-Learn	Performance Evaluation
The above tools were used to implement and evaluate the proposed system efficiently.

4.3 Development Environment
The project was developed using Python because of its extensive support for machine learning and deep learning applications. Google Colab and Jupyter Notebook were used as the primary development environments for model implementation and experimentation.
TensorFlow and Keras libraries were used for building and training the deep learning models. OpenCV was used for image preprocessing operations such as resizing and normalization. NumPy and Pandas were used for data manipulation, while Matplotlib was used to visualize training and testing results.
The development environment provided the necessary tools for implementing CycleGAN, CNN, and EfficientNet models and evaluating their performance on image datasets.
4.4 Dataset Implementation
The dataset plays a vital role in the successful implementation of deep learning models. In this project, a dataset consisting of human-created paintings and AI-generated paintings was used to train and evaluate the proposed system.
The dataset was collected from publicly available image sources and organized into separate categories. The primary objective was to create a balanced dataset that contained sufficient samples from both classes to ensure effective model training and evaluation.

Dataset Organization
The collected images were categorized into two main classes:
• Human-Created Paintings
• AI-Generated Paintings
Each category contained images representing different artistic styles, color compositions, textures, and visual patterns. Organizing the dataset into separate folders simplified the training and classification process.
The directory structure of the dataset is shown below:
Dataset
├── Human_Paintings
└── AI_Generated_Paintings
 
This structure allowed the deep learning models to automatically identify class labels during training.
Dataset Preparation
Before training the models, all images underwent preprocessing operations to ensure consistency across the dataset. The preprocessing steps included:
• Image resizing
• Image normalization
• Data augmentation
• Dataset splitting
Image resizing was performed to convert all images into a uniform resolution suitable for CycleGAN, CNN, and EfficientNet models. This step ensured that all images had the same dimensions during training.
Normalization was applied to scale pixel values into a standardized range, improving model convergence and training stability.
Data augmentation techniques such as flipping, rotation, zooming, and cropping were used to increase dataset diversity and reduce the risk of overfitting.
Dataset Splitting
After preprocessing, the dataset was divided into three subsets:
Dataset Type	Percentage
Training Set	70%
Validation Set	15%
Testing Set	15%
The training set was used to train the deep learning models. The validation set was used to monitor performance during training and optimize model parameters. The testing set was reserved for evaluating the final performance of the models on unseen data.
Dataset Usage in the Project
The prepared dataset was used in two major phases of the project:
Image Generation Phase
The images were provided as input to the CycleGAN model, which learned artistic patterns and generated AI-based paintings.
Image Classification Phase
The generated paintings and human-created paintings were used to train CNN and EfficientNet models for classification purposes.
The classification models learned visual features such as color distribution, texture patterns, artistic structures, and stylistic characteristics to distinguish between the two categories.
Importance of the Dataset
The quality and diversity of the dataset directly influence the performance of deep learning models. A well-prepared dataset enables better feature learning, improved classification accuracy, and more reliable image generation results.
The dataset used in this study provided sufficient variation in artistic styles and image characteristics, making it suitable for evaluating the relationship between human creativity and AI-generated creativity.
Figure 4.1 Dataset Loading and Organization
 
Figure 4.1 shows the successful loading of the Monet and Photo datasets used for training the CycleGAN model. The dataset contains Monet-style paintings and real-world photographs used for image generation and artistic style transfer.







Figure 4.2 Dataset Workflow
 


4.5 CycleGAN Implementation
CycleGAN was implemented to generate artistic paintings from image datasets and facilitate the comparison between AI-generated and human-created artwork. The model was selected because it can perform image-to-image translation without requiring paired training data.
The implementation process involved dataset loading, image preprocessing, model construction, training, and image generation.










Dataset Loading

 
The pre-processed dataset was loaded into the system using Python-based image processing libraries. Images from different artistic domains were organized into separate folders and supplied to the CycleGAN model for training.
Before training, the images were resized and normalized to ensure compatibility with the network architecture.
Generator Architecture
The Generator is responsible for transforming images from one domain into another. In this project, the generator learns artistic styles and creates paintings that resemble human-created artwork.
The generator consists of multiple convolutional layers, residual blocks, and upsampling layers. These layers enable the model to capture image features and generate visually realistic outputs.
The generator performs the following functions:
• Extracts image features.
• Learns artistic patterns.
• Applies style transformations.
• Generates new artistic images.
Discriminator Architecture
The Discriminator acts as a classifier that evaluates whether an image is real or generated.
Its primary objective is to distinguish between authentic paintings and images produced by the generator. During training, the discriminator continuously improves its ability to identify synthetic images.
The discriminator contains convolutional layers that analyse image textures, color, and visual structures to determine image authenticity.

Figure 4.3 CycleGAN Architecture
 
CycleGAN Implementation in Google Colab
 
Figure 4.3 illustrates the CycleGAN architecture used in this study. The generator network transforms input photographs into Monet-style paintings, while the discriminator network evaluates whether the generated images are authentic or artificially created. The implementation consists of two generators and two discriminators that enable bidirectional image translation between the photograph and painting domains.

Training Process
The CycleGAN model was trained using the prepared dataset. During training, generators and discriminators were updated simultaneously.
The training process involved the following steps:
1.	Load input images from both domains.
2.	Generate transformed images using the generator.
3.	Evaluate generated images using the discriminator.
4.	Calculate adversarial loss and cycle consistency loss.
5.	Update network weights through backpropagation.
6.	Repeat the process for multiple epochs.
The training continued until the generated images achieved satisfactory visual quality and artistic consistency.
Cycle Consistency Loss
Cycle Consistency Loss ensures that important image information is preserved during translation.
For example, when an image is converted from Domain A to Domain B and then reconstructed back to Domain A, the resulting image should closely resemble the original image.
This mechanism helps maintain image structure while applying artistic transformations.

Image Generation
After successful training, the CycleGAN model generated artistic paintings based on the learned styles present in the dataset.
The generated images exhibited:
• Artistic textures
• Color transformations
• Style adaptations
• Visual patterns similar to human-created artwork
These generated paintings formed the AI-generated artwork dataset used for subsequent classification tasks.
Output Visualization
The generated images were visualized and compared with the original input images to evaluate transformation quality.
The outputs demonstrated the ability of CycleGAN to learn artistic characteristics and produce visually appealing paintings. The generated images preserved important content while applying artistic style modifications.
Advantages of the Implemented CycleGAN Model
The implemented CycleGAN model offered several advantages:
• Ability to work with unpaired datasets.
• Realistic image generation.
• Preservation of image content.
• Effective artistic style transfer.
• High-quality generated outputs.
Role of CycleGAN in the Project
CycleGAN serves as the foundation of the image generation phase. It enables the creation of AI-generated paintings that can be compared with human-created artwork. The generated images are later classified using CNN and EfficientNet models to evaluate artistic similarities and classification performance.
Summary
The CycleGAN implementation successfully generated artistic images using deep learning techniques. The generated paintings demonstrated realistic artistic characteristics and provided the basis for further analysis and classification. The next stage of the project involves implementing CNN for painting classification.

4.6 CNN Implementation
Convolutional Neural Network (CNN) was implemented to classify paintings as either human-created or AI-generated. CNN was selected because of its ability to automatically extract image features and perform accurate image classification.
The CNN model was trained using the preprocessed painting dataset. During training, the model learned visual characteristics such as color distribution, texture patterns, artistic structures, and style-related features present in the images.
CNN Model Construction
The CNN architecture consisted of multiple layers designed to extract image features and perform classification.
The architecture included:
• Input Layer
• Convolution Layers
• ReLU Activation Layers
• Max Pooling Layers
• Fully Connected Layers
• Output Layer
The input layer received normalized images from the dataset. Convolution layers extracted image features, while pooling layers reduced feature dimensions and computational complexity.
The fully connected layers combined the extracted features and produced classification results.


Image Input Processing
Before training, all images were resized to a fixed resolution and normalized to ensure consistency throughout the dataset.
The images were then converted into numerical arrays suitable for neural network processing. This allowed the CNN model to learn patterns directly from image data.
Feature Extraction
The convolution layers automatically learned image features during training. These features included:
• Edges
• Shapes
• Colors
• Textures
• Artistic patterns
The extracted features helped the model differentiate between AI-generated and human-created paintings.


Figure 4.4 CNN Classification Process
 
CNN Training Configuration
The CNN model was trained using the prepared dataset and predefined hyperparameters.
The training configuration included:
Parameter	Value
Optimizer	Adam
Loss Function	Categorical Crossentropy
Batch Size	32
Epochs	20–50 (depending on training)
Activation Function	ReLU
Output Function	Softmax
The Adam optimizer was used because it provides efficient weight updates and faster convergence during training.


Model Training
The CNN model was trained using the training dataset, while the validation dataset was used to monitor performance during training.
The training process involved:
1.	Feeding images into the network.
2.	Extracting image features.
3.	Computing classification predictions.
4.	Calculating classification loss.
5.	Updating model weights using backpropagation.
6.	Repeating the process across multiple epochs.
As training progressed, the model gradually improved its ability to classify paintings correctly.
Model Validation
The validation dataset was used to evaluate model performance during training and detect overfitting.
Validation accuracy and validation loss were monitored after each training epoch. This helped ensure that the model generalized well to unseen data.
Performance Evaluation
After training, the CNN model was evaluated using the testing dataset.
The following evaluation metrics were used:
• Accuracy
• Precision
• Recall
• F1-Score
• Confusion Matrix
These metrics provided a detailed assessment of the model's classification performance.
Classification Results
The trained CNN model successfully classified paintings into two categories:
• Human-Created Paintings
• AI-Generated Paintings
The model demonstrated the ability to identify visual differences between the two classes based on learned image features.

Training and Validation Graphs
The training process generated:
• Accuracy Graph
• Validation Accuracy Graph
• Loss Graph
• Validation Loss Graph
These graphs were analyzed to evaluate learning behavior and model performance.
Summary
The CNN implementation successfully classified paintings using deep learning techniques. The model learned meaningful visual features and achieved satisfactory classification performance. The results obtained from CNN serve as a baseline for comparison with the EfficientNet model, which is implemented in the next section.

4.7 EfficientNet Implementation
EfficientNet was implemented as the advanced image classification model in this project. The model was selected because of its high classification accuracy and efficient use of computational resources. EfficientNet utilizes a compound scaling approach that balances network depth, width, and image resolution to achieve superior performance.
The primary objective of implementing EfficientNet was to classify paintings as either human-created or AI-generated and compare its performance with the CNN model.

EfficientNet Architecture
EfficientNet is based on a family of deep learning models ranging from EfficientNet-B0 to EfficientNet-B7. These models are developed using a compound scaling strategy that improves classification performance while maintaining computational efficiency.
The EfficientNet architecture consists of:
• Input Layer
• Convolution Layers
• MBConv Blocks
• Batch Normalization Layers
• Activation Functions
• Global Average Pooling Layer
• Fully Connected Layer
• Output Layer
These layers work together to extract complex image features and perform accurate image classification.
Transfer Learning Approach
Transfer learning was employed to improve model performance and reduce training time. A pre-trained EfficientNet model was used as the base network, allowing the model to leverage previously learned image features.
The final classification layers were modified to suit the requirements of this project. The output layer was configured to classify images into two categories:
• Human-Created Paintings
• AI-Generated Paintings
Transfer learning improved feature extraction capabilities and enhanced classification accuracy.








Figure 4.5 EfficientNet Classification Workflow
 
Image Processing and Feature Extraction
The pre-processed images were supplied to the EfficientNet model for training and testing. EfficientNet automatically extracted visual features such as:
• Color patterns
• Image textures
• Artistic structures
• Shape information
• Style characteristics
The extracted features were used to distinguish between human-created and AI-generated paintings.
Training Configuration
The EfficientNet model was trained using predefined hyperparameters.
Table 4.1 EfficientNet Training Parameters
Parameter	Value
Optimizer	Adam
Loss Function	Categorical Crossentropy
Batch Size	32
Epochs	20–50
Learning Rate	0.001
Activation Function	ReLU
Output Function	Softmax
The Adam optimizer was used to improve convergence speed and training efficiency.
Model Training
The training process involved:
1.	Loading the dataset.
2.	Preprocessing images.
3.	Initializing the EfficientNet architecture.
4.	Training the model using labeled images.
5.	Evaluating performance using validation data.
6.	Testing the model on unseen images.
During training, EfficientNet learned complex image representations and gradually improved classification performance.

Performance Evaluation
The trained EfficientNet model was evaluated using the testing dataset. Performance was measured using:
• Accuracy
• Precision
• Recall
• F1-Score
• Confusion Matrix
These evaluation metrics provided a comprehensive assessment of classification performance.

Classification Results
The EfficientNet model successfully classified paintings into their respective categories. Due to its advanced architecture and feature extraction capabilities, EfficientNet achieved strong performance in distinguishing AI-generated artwork from human-created paintings.
The model demonstrated improved accuracy and better generalization compared to traditional CNN architectures.
Comparison with CNN
Both CNN and EfficientNet were implemented for painting classification. However, EfficientNet offered several advantages:
• Better feature extraction.
• Higher classification accuracy.
• Reduced computational complexity.
• Improved scalability.
The comparative analysis helped determine the most effective model for artistic image classification.
Summary
The EfficientNet implementation successfully classified paintings using an advanced deep learning architecture. The model demonstrated strong performance and effective feature extraction capabilities. The results obtained from EfficientNet were compared with CNN to evaluate the effectiveness of different classification approaches. These findings contribute to the overall analysis of artificial creativity and human creativity within the scope of this project.
4.8 Training Process and Model Execution
The training process is a critical stage in the implementation of deep learning models. During this phase, the models learn patterns, features, and relationships present in the dataset. In this project, both CNN and EfficientNet models were trained using preprocessed images of human-created and AI-generated paintings.
The objective of training was to enable the models to accurately classify paintings based on their visual characteristics and artistic features.
Training Workflow
The overall training workflow followed a systematic sequence of steps:
1.	Dataset loading and preprocessing.
2.	Splitting the dataset into training, validation, and testing sets.
3.	Building the CNN and EfficientNet architectures.
4.	Configuring training parameters.
5.	Training the models using labeled images.
6.	Monitoring training and validation performance.
7.	Evaluating model performance on unseen data.
8.	Saving the trained models for future predictions.
This workflow ensured that the models learned meaningful features and achieved reliable classification performance.
Model Execution Process
The execution process begins when images are provided as input to the trained model. The images pass through multiple layers where feature extraction and classification take place.
The execution process includes:
• Image loading
• Feature extraction
• Pattern recognition
• Classification
• Output generation
The models analyze image characteristics and predict whether a painting is human-created or AI-generated.
Epoch-Based Training
Training was performed across multiple epochs. An epoch represents one complete pass through the entire training dataset.
During each epoch:
• Images were processed by the model.
• Predictions were generated.
• Classification errors were calculated.
• Model weights were updated using backpropagation.
As the number of epochs increased, the models gradually improved their learning and classification performance.






Figure 4.6 Training Workflow
 

Loss Reduction During Training
Loss represents the difference between predicted outputs and actual class labels. The objective of model training is to minimize this loss value.
During training, the optimizer continuously adjusted model parameters to reduce classification errors. A decreasing loss value indicates that the model is learning effectively from the dataset.
Training loss and validation loss were monitored after each epoch to evaluate model performance and detect potential overfitting.

Accuracy Improvement
Accuracy measures the percentage of correctly classified images. As training progressed, the models improved their ability to recognize image patterns and classify paintings correctly.
Training accuracy and validation accuracy were recorded throughout the training process. These metrics were later used to compare the performance of CNN and EfficientNet models.
The observed improvement in accuracy demonstrated the effectiveness of deep learning techniques for artistic image classification.
Model Optimization
Various optimization techniques were applied to improve model performance:
• Data augmentation
• Learning rate optimization
• Batch normalization
• Transfer learning
• Early stopping
These techniques enhanced model generalization and reduced the risk of overfitting.
Model Saving and Deployment
After successful training, the final versions of the CNN and EfficientNet models were saved for future use.
Saving the trained models allows them to be reused without repeating the training process. The saved models can later be loaded to classify new paintings and generate predictions.
The model files store learned weights, network architecture, and training parameters, making them suitable for deployment and further experimentation.
Training Outputs
The training process generated several outputs that were used for analysis:
• Training Accuracy Graph
• Validation Accuracy Graph
• Training Loss Graph
• Validation Loss Graph
• Classification Reports
• Confusion Matrices
These outputs provide valuable insights into model behavior and performance.
4.9 Summary
This section presented the training process and execution workflow of the CNN and EfficientNet models. The models were trained using preprocessed image datasets and evaluated using various performance metrics. The training results demonstrated the effectiveness of deep learning techniques in painting classification and prepared the foundation for the detailed analysis presented in the next chapter.






CHAPTER 5 – RESULTS AND DISCUSSION
Table 5.1 CNN Performance Metrics
Metric                           	                                                             Value
Accuracy	                                                               98%
Precision	                                                               98%
Recall	                                                               98%
F1-Score	                                                               98%
The CNN model achieved an overall classification accuracy of 98%. The model successfully extracted visual features such as textures, color distributions, and artistic structures from both human-created and AI-generated paintings. The high precision, recall, and F1-score indicate the effectiveness of CNN in distinguishing between the two categories.

5.2 CycleGAN Generated Paintings
The CycleGAN model was successfully trained to generate artistic paintings from input images. The generated images demonstrated the model's ability to learn artistic styles and apply them to photographs while preserving important visual content.
The generated paintings exhibited various artistic characteristics, including:
• Style transformation
• Color adaptation
• Texture enhancement
• Artistic pattern generation
The generated outputs showed that CycleGAN was capable of producing visually appealing paintings that closely resembled human-created artwork.
The quality of generated images improved gradually during training as the model learned artistic features from the dataset.









Figure 5.1 Generated Monet-Style Paintings After Training
 

Figure 5.1 presents the final artistic images generated by the trained CycleGAN model. The left column contains the original photographs, while the right column displays the corresponding Monet-style paintings generated by the model. The results demonstrate successful artistic style transfer and image generation.


5.3 CNN Results
The CNN model was trained using the prepared dataset of human-created and AI-generated paintings. During training, the model learned visual characteristics such as textures, color patterns, brushstroke structures, and artistic features.
The training and validation accuracy increased steadily throughout the training process, indicating successful learning.
Similarly, the loss values decreased over multiple epochs, demonstrating effective optimization and convergence.
The CNN model successfully classified paintings into the following categories:
• Human-Created Paintings
• AI-Generated Paintings

Table 5.1 CNN Performance Metrics
 

5.4 EfficientNet Results
Table 5.2 EfficientNet Performance Metrics
F1-Score	                                                          98%
The EfficientNet model achieved superior classification performance due to its advanced architecture and efficient feature extraction capabilities. The model demonstrated strong generalization ability and successfully identified subtle differences between human-created and AI-generated paintings. The high evaluation metrics confirm the effectiveness of EfficientNet for artistic image classification tasks.
Figure 5.5 presents the EfficientNet loss graphs.
The EfficientNet model successfully classified paintings into their respective categories with high accuracy.
Table 5.2 EfficientNet Performance Metrics
 
5.5 Model Comparison
To evaluate the effectiveness of the proposed classification models, the performance of CNN and EfficientNet was compared using various evaluation metrics. These metrics include Accuracy, Precision, Recall, and F1-Score.
Both models were trained and tested using the same dataset consisting of human-created and AI-generated paintings. The comparison helps identify the model that provides better classification performance and feature extraction capability.
Table 5.3 Comparison of CNN and EfficientNet
 
The comparison results indicate that both CNN and EfficientNet achieved excellent classification performance. However, EfficientNet demonstrated slightly better recall and stronger feature extraction capabilities. The compound scaling mechanism used in EfficientNet enabled the model to capture more complex visual patterns while maintaining computational efficiency. Overall, EfficientNet emerged as the most effective classification model for distinguishing between human-created and AI-generated paintings.
The results indicate that both models performed effectively in classifying paintings. However, EfficientNet achieved better overall performance due to its advanced architecture and efficient feature extraction capabilities.
EfficientNet demonstrated higher classification accuracy and better generalization when compared to the traditional CNN model. The compound scaling strategy employed by EfficientNet enabled the model to learn more complex image features while maintaining computational efficiency.
CNN also produced satisfactory results and successfully identified visual patterns present in both human-created and AI-generated paintings. However, its performance was slightly lower than EfficientNet in terms of classification accuracy and feature representation.
The comparison also revealed that EfficientNet required fewer parameters while achieving superior performance. This highlights the effectiveness of modern deep learning architectures in image classification tasks.

Figure 5.6 Performance Comparison Between CNN and EfficientNet

 
Figure 5.6 compares the performance of CNN and EfficientNet using Accuracy, Precision, Recall, and F1-Score metrics. EfficientNet achieved slightly higher recall, while both models demonstrated excellent classification performance.

 
5.6 Discussion of Findings
The results obtained from this study demonstrate the effectiveness of Artificial Intelligence in generating and classifying artistic images. The implementation of CycleGAN, CNN, and EfficientNet provided valuable insights into the similarities and differences between human-created paintings and AI-generated paintings.
The CycleGAN model successfully generated artistic images that exhibited visual characteristics similar to human-created artwork. The generated paintings demonstrated realistic color distributions, texture patterns, and artistic styles. These results indicate that Artificial Intelligence can learn artistic features from existing datasets and apply them to create visually appealing images.
The generated paintings were further analyzed using CNN and EfficientNet classification models. Both models successfully learned visual patterns and artistic characteristics from the dataset. The classification results indicate that deep learning techniques are capable of distinguishing between human-created and AI-generated paintings with a high degree of accuracy.
The CNN model produced satisfactory classification performance by extracting image features such as textures, shapes, colors, and artistic structures. The model demonstrated the ability to recognize meaningful visual patterns and classify paintings effectively. However, some classification errors were observed, particularly in cases where AI-generated paintings closely resembled human-created artwork.
EfficientNet achieved superior performance compared to CNN across all evaluation metrics. The improved results can be attributed to EfficientNet’s advanced architecture and compound scaling approach, which enables better feature extraction and improved learning efficiency. EfficientNet was able to identify subtle differences between the two categories of paintings and demonstrated stronger generalization capabilities.
The comparison between CNN and EfficientNet confirms that advanced deep learning architectures can significantly improve image classification performance. EfficientNet’s ability to achieve higher accuracy with fewer parameters highlights its effectiveness in artistic image analysis tasks.
One of the most significant findings of this study is that AI-generated paintings can closely imitate the visual appearance of human-created artwork. In many cases, the generated images exhibited artistic qualities that were difficult to distinguish from human paintings. This finding demonstrates the growing capability of Artificial Intelligence in creative applications and artistic content generation.
At the same time, the study suggests that human creativity remains unique due to factors such as emotional expression, personal experiences, cultural influences, and individual artistic intent. While AI can replicate visual styles and patterns, it does not possess human emotions or subjective experiences that often influence artistic creation.
The findings also highlight the potential of Artificial Intelligence as a supportive tool for artists and designers. AI-generated art can assist in creative exploration, idea generation, and artistic experimentation. Rather than replacing human creativity, AI can serve as a complementary technology that enhances creative workflows.
Overall, the results demonstrate that Artificial Intelligence has achieved remarkable progress in artistic image generation and classification. The successful implementation of CycleGAN, CNN, and EfficientNet confirms the effectiveness of deep learning techniques in analyzing and generating creative visual content. The study contributes to a better understanding of the relationship between artificial creativity and human creativity in the field of digital art.
5.7 Summary
This chapter presented the results and discussion obtained from the implementation of CycleGAN, CNN, and EfficientNet models. The objective of the study was to generate artistic paintings using Artificial Intelligence and compare them with human-created paintings through image classification techniques.
The CycleGAN model successfully generated artistic images by learning visual styles and patterns from the training dataset. The generated paintings demonstrated realistic artistic characteristics, including color adaptation, texture enhancement, and style transformation. These results confirmed the effectiveness of CycleGAN in artistic image generation and image-to-image translation tasks.
The CNN model was implemented as the first classification model and achieved satisfactory performance in distinguishing between human-created and AI-generated paintings. The model successfully extracted visual features such as shapes, textures, colors, and artistic patterns, enabling effective image classification.
EfficientNet was implemented as an advanced classification model and demonstrated superior performance compared to CNN. The model achieved higher accuracy and better feature extraction capabilities due to its compound scaling architecture. The results indicated that EfficientNet was more effective in identifying subtle differences between human-created and AI-generated artwork.
The comparative analysis revealed that both CNN and EfficientNet are capable of classifying paintings accurately; however, EfficientNet provided better overall performance across evaluation metrics such as Accuracy, Precision, Recall, and F1-Score. This confirms the effectiveness of modern deep learning architectures in image classification applications.
The findings of this study also highlight the growing capabilities of Artificial Intelligence in creative domains. AI-generated paintings were able to imitate many characteristics of human-created artwork, demonstrating the potential of deep learning models in artistic content generation. However, human creativity continues to remain unique due to emotional expression, personal experiences, imagination, and cultural influences.
Overall, the results achieved in this project successfully fulfilled the research objectives and demonstrated the effectiveness of CycleGAN, CNN, and EfficientNet in artistic image generation and classification. The outcomes provide valuable insights into the relationship between artificial creativity and human creativity and establish a foundation for future research in AI-assisted art generation and analysis.




CHAPTER 6 – CONCLUSION AND RECOMMENDATIONS
6.1 Conclusion
The primary objective of this study was to compare AI-generated paintings and human-created paintings using advanced deep learning techniques. The research successfully implemented CycleGAN for artistic image generation and utilized CNN and EfficientNet models for image classification and analysis.
The CycleGAN model demonstrated the ability to generate visually appealing paintings by learning artistic styles and patterns from the training dataset. The generated images exhibited realistic artistic characteristics, including texture variations, color transformations, and style adaptations. These results highlight the capability of Artificial Intelligence to create artwork that closely resembles human-created paintings.
The classification experiments conducted using CNN and EfficientNet showed that deep learning models can effectively distinguish between human-created and AI-generated paintings. Both models achieved satisfactory performance; however, EfficientNet outperformed CNN due to its advanced architecture and superior feature extraction capabilities.
The findings of this research indicate that Artificial Intelligence has made significant progress in creative applications and artistic content generation. AI systems can imitate artistic styles and generate high-quality paintings, demonstrating their potential in creative industries. However, human creativity continues to possess unique qualities such as emotional expression, imagination, personal experiences, and cultural influences that cannot be fully replicated by machines.
Overall, the study successfully achieved its objectives and demonstrated the effectiveness of CycleGAN, CNN, and EfficientNet in artistic image generation and classification. The research contributes to a deeper understanding of the relationship between artificial creativity and human creativity and highlights the growing role of Artificial Intelligence in the field of digital art.
6.2 Recommendations
Based on the findings of this study, several recommendations can be made for future research and practical applications:
1.	Larger and more diverse datasets should be used to improve the quality of generated images and classification accuracy.
2.	Advanced image generation models such as StyleGAN and diffusion-based models can be explored to achieve more realistic artistic outputs.
3.	Additional classification models may be implemented and compared with CNN and EfficientNet to identify the most effective approach.
4.	Future studies may investigate AI-generated creativity in other creative fields such as music, literature, animation, and graphic design.
5.	Explainable Artificial Intelligence (XAI) techniques can be incorporated to better understand how deep learning models make classification decisions.
6.	Collaborative systems combining human creativity and Artificial Intelligence can be developed to support artists and designers in creative workflows.
These recommendations may help enhance future research and expand the applications of Artificial Intelligence in artistic and creative domains.


6.3 Limitations
Despite the successful implementation of the project, several limitations were identified during the research process.
1.	The study was limited by the size and availability of the dataset used for training and testing.
2.	Training deep learning models required significant computational resources and processing time.
3.	The evaluation focused primarily on visual characteristics and classification performance rather than subjective artistic interpretation.
4.	The generated paintings depended heavily on the quality and diversity of the training dataset.
5.	Human creativity involves emotional, cultural, and psychological factors that cannot be fully measured using computational techniques.
6.	The study concentrated on digital paintings and did not consider other forms of artistic expression such as sculpture, music, or literature.
These limitations provide opportunities for future improvements and further research in the field of AI-generated creativity.

6.4 Future Scope
The future scope of this research is broad due to the rapid advancement of Artificial Intelligence technologies.
Future research can focus on integrating more advanced generative models to produce highly realistic and diverse artwork. The use of larger datasets and improved training techniques may further enhance image generation quality and classification performance.
Researchers can explore the application of Artificial Intelligence in other creative domains, including music composition, story generation, animation, and multimedia content creation. Cross-disciplinary studies combining psychology, art, and Artificial Intelligence may also provide deeper insights into the nature of creativity.
Future systems may incorporate real-time artistic collaboration between humans and AI, enabling artists to work alongside intelligent creative assistants. Such systems could support idea generation, style experimentation, and personalized artistic creation.
As Artificial Intelligence continues to evolve, its role in creative industries is expected to expand significantly. Future developments will likely strengthen the partnership between human creativity and machine intelligence, creating new opportunities for innovation and artistic expression.


References:
Goodfellow, I., Pouget-Abadie, J., Mirza, M., Xu, B., Warde-Farley, D., Ozair, S., Courville, A., & Bengio, Y. (2014). Generative adversarial nets. In Proceedings of the Advances in Neural Information Processing Systems (NeurIPS), 27, 2672–2680.
Zhu, J. Y., Park, T., Isola, P., & Efros, A. A. (2017). Unpaired image-to-image translation using cycle-consistent adversarial networks. Proceedings of the IEEE International Conference on Computer Vision (ICCV), 2223–2232.
Tan, M., & Le, Q. (2019). EfficientNet: Rethinking model scaling for convolutional neural networks. Proceedings of the International Conference on Machine Learning (ICML), 6105–6114.
LeCun, Y., Bengio, Y., & Hinton, G. (2015). Deep learning. Nature, 521(7553), 436–444.
Krizhevsky, A., Sutskever, I., & Hinton, G. (2012). ImageNet classification with deep convolutional neural networks. Advances in Neural Information Processing Systems, 25, 1097–1105.
Radford, A., Metz, L., & Chintala, S. (2015). Unsupervised representation learning with deep convolutional generative adversarial networks.
He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep residual learning for image recognition. Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 770–778.
Karras, T., Laine, S., & Aila, T. (2019). A style-based generator architecture for generative adversarial networks. IEEE Transactions on Pattern Analysis and Machine Intelligence.
Chollet, F. (2017). Deep learning with Python. Manning Publications.
Russell, S., & Norvig, P. (2021). Artificial intelligence: A modern approach (4th ed.). Pearson Education.
Bishop, C. M. (2006). Pattern recognition and machine learning. Springer.
Murphy, K. P. (2012). Machine learning: A probabilistic perspective. MIT Press.
Géron, A. (2022). Hands-on machine learning with Scikit-Learn, Keras, and TensorFlow (3rd ed.). O’Reilly Media.
Frid-Adar, M., Klang, E., Amitai, M., Goldberger, J., & Greenspan, H. (2018). Synthetic data augmentation using GAN for improved liver lesion classification.
Choi, Y., Choi, M., Kim, M., Ha, J., Kim, S., & Choo, J. (2018). StarGAN: Unified generative adversarial networks for multi-domain image-to-image translation.
Ramesh, A., Pavlov, M., Goh, G., Gray, S., Voss, C., Radford, A., Chen, M., & Sutskever, I. (2021). Zero-shot text-to-image generation.
Isola, P., Zhu, J. Y., Zhou, T., & Efros, A. A. (2017). Image-to-image translation with conditional adversarial networks.
Nielsen, M. (2015). Neural networks and deep learning. Determination Press.
Szeliski, R. (2022). Computer vision: Algorithms and applications (2nd ed.). Springer.
Haykin, S. (2009). Neural networks and learning machines (3rd ed.). Pearson Education.
APPENDIX A – SOURCE CODE
This appendix contains the Python implementation used for:
• Dataset preprocessing
• CycleGAN model implementation
• CNN model implementation
• EfficientNet model implementation
• Model training and evaluation
• Accuracy and loss visualization

CycleGAN Model Initialization:
with strategy.scope():
    monet_generator = Generator()
    photo_generator = Generator()

    monet_discriminator = Discriminator()
    photo_discriminator = Discriminator()

APPENDIX B – DATASET DETAILS
Dataset 
Human-Created and AI-Generated Painting Dataset
Dataset Categories:
• Human-Created Paintings
• AI-Generated Paintings






TFRecord Dataset Distribution:
 
Note: The dataset is provided in TFRecord format and consists of 5 Monet TFRecord files and 20 Photo TFRecord files, each containing multiple images used during CycleGAN training.


Dataset Split:
Dataset Type	Percentage
Training Set	70%
Validation Set	15%
Testing Set	15%
Image Format:
• JPG
• PNG
Image Resolution:
• Standardized during preprocessing	

APPENDIX C – TRAINING OUTPUTS:
This appendix contains screenshots of the CycleGAN training process and generated outputs obtained during model execution in Google Colab.
Include:
Figure C.1 Dataset Loading Output
Figure C.2 CycleGAN Architecture Implementation
Figure C.3 Initial Image Translation Using CycleGAN
Figure C.4 CycleGAN Training Progress
Figure C.5 Generated Monet-Style Paintings After Training


APPENDIX D – CONFUSION MATRICES
The confusion matrices provide detailed information regarding classification performance.Include:
Figure D.1 CNN Confusion Matrix
Actual / Predicted	Human	AI
Human	TP	FN
AI	FP	TN
Figure D.2 EfficientNet Confusion Matrix

APPENDIX E – GENERATED PAINTING SAMPLES
Figure E.1 Generated Monet-Style Painting Samples
 

Figure E.1 presents sample paintings generated by the CycleGAN model. The model transformed real-world photographs into Monet-style artistic images while preserving the original scene content. The generated images exhibit artistic characteristics such as enhanced color composition, painterly textures, brushstroke-like patterns, and stylistic visual effects inspired by Monet paintings. These results demonstrate the effectiveness of CycleGAN in performing artistic style transfer and image generation.

