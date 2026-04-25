# Machine Learning From Scratch (Tiếng Việt)

> Bộ mã nguồn Python triển khai các thuật toán Machine Learning từ đầu (**from scratch**) giúp bạn học nhanh bản chất, dễ đọc, dễ mở rộng.
>
> **Thực hiện bởi ITPrep Team** – Website: [https://itprep.com.vn/](https://itprep.com.vn/)

## Giới thiệu
**Machine Learning From Scratch** là dự án mã nguồn mở tập trung vào việc cài đặt các mô hình học máy phổ biến bằng Python, với mục tiêu:
- Hiểu rõ cơ chế hoạt động bên trong của từng thuật toán.
- Học theo hướng trực quan, dễ thực hành và dễ tùy biến.
- Phù hợp cho người mới học AI/ML, sinh viên CNTT, và lập trình viên muốn củng cố nền tảng.

Nếu bạn đang tìm tài liệu về **Machine Learning cơ bản**, **thuật toán AI từ đầu**, hoặc **Python ML code thực chiến**, đây là một repository rất đáng để bắt đầu.

## Mục lục
- [Giới thiệu](#giới-thiệu)
- [Điểm nổi bật](#điểm-nổi-bật)
- [Cài đặt](#cài-đặt)
- [Chạy ví dụ nhanh](#chạy-ví-dụ-nhanh)
- [Danh sách thuật toán đã triển khai](#danh-sách-thuật-toán-đã-triển-khai)
  - [Supervised Learning](#supervised-learning)
  - [Unsupervised Learning](#unsupervised-learning)
  - [Reinforcement Learning](#reinforcement-learning)
  - [Deep Learning](#deep-learning)
- [Đóng góp](#đóng-góp)
- [Liên hệ](#liên-hệ)

## Điểm nổi bật
- **Code dễ đọc:** tập trung vào tính minh bạch thay vì tối ưu hóa quá mức.
- **Học bản chất ML:** nắm vững toán và logic đằng sau mô hình.
- **Đa dạng thuật toán:** từ hồi quy, phân loại, gom cụm đến GAN, CNN, RNN.
- **Nhiều ví dụ thực thi:** có sẵn file demo trong thư mục `mlfromscratch/examples/`.

## Cài đặt
```bash
git clone https://github.com/eriklindernoren/ML-From-Scratch
cd ML-From-Scratch
python setup.py install
```

Hoặc cài dependencies thủ công:
```bash
pip install -r requirements.txt
```

## Chạy ví dụ nhanh
### 1) Polynomial Regression
```bash
python mlfromscratch/examples/polynomial_regression.py
```

### 2) CNN Classification
```bash
python mlfromscratch/examples/convolutional_neural_network.py
```

### 3) DBSCAN Clustering
```bash
python mlfromscratch/examples/dbscan.py
```

### 4) Deep Q-Network
```bash
python mlfromscratch/examples/deep_q_network.py
```

### 5) Genetic Algorithm
```bash
python mlfromscratch/examples/genetic_algorithm.py
```

## Danh sách thuật toán đã triển khai

### Supervised Learning
- [Adaboost](mlfromscratch/supervised_learning/adaboost.py)
- [Bayesian Regression](mlfromscratch/supervised_learning/bayesian_regression.py)
- [Decision Tree](mlfromscratch/supervised_learning/decision_tree.py)
- [Elastic Net](mlfromscratch/supervised_learning/regression.py)
- [Gradient Boosting](mlfromscratch/supervised_learning/gradient_boosting.py)
- [K Nearest Neighbors](mlfromscratch/supervised_learning/k_nearest_neighbors.py)
- [Lasso Regression](mlfromscratch/supervised_learning/regression.py)
- [Linear Discriminant Analysis](mlfromscratch/supervised_learning/linear_discriminant_analysis.py)
- [Linear Regression](mlfromscratch/supervised_learning/regression.py)
- [Logistic Regression](mlfromscratch/supervised_learning/logistic_regression.py)
- [Multi-class LDA](mlfromscratch/supervised_learning/multi_class_lda.py)
- [Multilayer Perceptron](mlfromscratch/supervised_learning/multilayer_perceptron.py)
- [Naive Bayes](mlfromscratch/supervised_learning/naive_bayes.py)
- [Neuroevolution](mlfromscratch/supervised_learning/neuroevolution.py)
- [Particle Swarm Optimization](mlfromscratch/supervised_learning/particle_swarm_optimization.py)
- [Perceptron](mlfromscratch/supervised_learning/perceptron.py)
- [Polynomial Regression](mlfromscratch/supervised_learning/regression.py)
- [Random Forest](mlfromscratch/supervised_learning/random_forest.py)
- [Ridge Regression](mlfromscratch/supervised_learning/regression.py)
- [Support Vector Machine](mlfromscratch/supervised_learning/support_vector_machine.py)
- [XGBoost](mlfromscratch/supervised_learning/xgboost.py)

### Unsupervised Learning
- [Apriori](mlfromscratch/unsupervised_learning/apriori.py)
- [Autoencoder](mlfromscratch/unsupervised_learning/autoencoder.py)
- [DBSCAN](mlfromscratch/unsupervised_learning/dbscan.py)
- [FP-Growth](mlfromscratch/unsupervised_learning/fp_growth.py)
- [Gaussian Mixture Model](mlfromscratch/unsupervised_learning/gaussian_mixture_model.py)
- [Generative Adversarial Network](mlfromscratch/unsupervised_learning/generative_adversarial_network.py)
- [Genetic Algorithm](mlfromscratch/unsupervised_learning/genetic_algorithm.py)
- [K-Means](mlfromscratch/unsupervised_learning/k_means.py)
- [Partitioning Around Medoids](mlfromscratch/unsupervised_learning/partitioning_around_medoids.py)
- [Principal Component Analysis](mlfromscratch/unsupervised_learning/principal_component_analysis.py)
- [Restricted Boltzmann Machine](mlfromscratch/unsupervised_learning/restricted_boltzmann_machine.py)

### Reinforcement Learning
- [Deep Q-Network](mlfromscratch/reinforcement_learning/deep_q_network.py)

### Deep Learning
- [Neural Network](mlfromscratch/deep_learning/neural_network.py)
- [Layers](mlfromscratch/deep_learning/layers.py)
  - Activation Layer
  - Average Pooling Layer
  - Batch Normalization Layer
  - Constant Padding Layer
  - Convolutional Layer
  - Dropout Layer
  - Flatten Layer
  - Dense Layer
  - RNN Layer
  - Max Pooling Layer
  - Reshape Layer
  - Up Sampling Layer
  - Zero Padding Layer
- Model tham khảo:
  - [Convolutional Neural Network](mlfromscratch/examples/convolutional_neural_network.py)
  - [Multilayer Perceptron](mlfromscratch/examples/multilayer_perceptron.py)
  - [Recurrent Neural Network](mlfromscratch/examples/recurrent_neural_network.py)

## Đóng góp
Bạn có thể đóng góp bằng cách:
- Tạo issue đề xuất thuật toán mới.
- Cải thiện hiệu năng hoặc refactor code rõ ràng hơn.
- Bổ sung ví dụ thực tế, notebook hoặc tài liệu tiếng Việt.

## Liên hệ
- Dự án gốc: [eriklindernoren/ML-From-Scratch](https://github.com/eriklindernoren/ML-From-Scratch)
- Đơn vị biên soạn README tiếng Việt: **ITPrep Team**
- Website chính thức: [https://itprep.com.vn/](https://itprep.com.vn/)

---
Nếu bạn muốn, ITPrep Team có thể tiếp tục tối ưu README theo hướng **chuẩn SEO GitHub nâng cao** (thêm badge, từ khóa dài, FAQ, roadmap, benchmark và ảnh minh họa).
