# GRCN-BERT
RPC Using GRCN-BERT
# File Tree: GRCN-BERT (HCIS'25)

Generated on: 8/12/2025, 2:45:09 PM
Root path: `c:\Users\romeo\GRCN-BERT (HCIS'25)`

```
├── 📁 .ipynb_checkpoints/
│   └── 📓 GRCN_BERT-checkpoint.ipynb
├── 📁 .qodo/ 🚫 (auto-hidden)
├── 📁 2025.08.08 results/
│   ├── 📊 ablation_arxiv_no_cosine.xlsx
│   ├── 📊 ablation_dblp.xlsx
│   └── 📊 analysis_metrics.xlsx
├── 📁 Sliding_window result/
│   ├── 📁 Recent result/
│   │   └── 📊 F1_scores_window_Topn.xlsx
│   ├── 📊 DBLP_sliding_window_result.xlsx
│   ├── 📊 Elsevier_sliding_window_result.xlsx
│   ├── 📊 PubMed_sliding_window_results.xlsx
│   └── 📊 arxiv_sliding_window_result.xlsx
├── 📁 courpas/
│   ├── 📁 .ipynb_checkpoints/
│   │   └── 📄 arXiv_word_list-checkpoint.txt
│   ├── 📄 DBLP_tokenize_sentences.txt
│   ├── 📄 DBLP_word_list.txt
│   ├── 📄 Elsevier_tokenize_sentences.txt
│   ├── 📄 Elsevier_word_list.txt
│   ├── 📄 PubMed_tokenize_sentences.txt
│   ├── 📄 PubMed_word_list.txt
│   ├── 📄 arXiv_tokenize_sentences.txt
│   └── 📄 arXiv_word_list.txt
├── 📁 datasets/
│   ├── 📄 DBLP_2023.csv
│   ├── 📄 arXiv_2023.csv
│   ├── 📄 elsevier.json
│   └── 📄 pubmed_2023.csv
├── 📁 graph_data/
│   ├── 📄 DBLP_adj.npy
│   ├── 📄 Elsevier_adj.npy
│   ├── 📄 PubMed_adj.npy
│   └── 📄 arXiv_adj.npy
├── 📁 labels/
│   ├── 📄 DBLP_top_10_doc_labels.csv
│   ├── 📄 DBLP_top_15_doc_labels.csv
│   ├── 📄 DBLP_top_20_doc_labels.csv
│   ├── 📄 DBLP_top_5_doc_labels.csv
│   ├── 📄 Elsevier_top_10_doc_labels.csv
│   ├── 📄 Elsevier_top_15_doc_labels.csv
│   ├── 📄 Elsevier_top_20_doc_labels.csv
│   ├── 📄 Elsevier_top_5_doc_labels.csv
│   ├── 📄 PubMed_top_10_doc_labels.csv
│   ├── 📄 PubMed_top_15_doc_labels.csv
│   ├── 📄 PubMed_top_20_doc_labels.csv
│   ├── 📄 PubMed_top_5_doc_labels.csv
│   ├── 📄 arXiv_top_10_doc_labels.csv
│   ├── 📄 arXiv_top_15_doc_labels.csv
│   ├── 📄 arXiv_top_20_doc_labels.csv
│   └── 📄 arXiv_top_5_doc_labels.csv
├── 📁 over-smoothing result/
│   ├── 🖼️ Edge Homophily Score.png
│   ├── 📊 Edge_Homophily_Score_Layers_Top10.xlsx
│   ├── 📊 Layer_Wise_Representation_Distance_Top10.xlsx
│   ├── 🖼️ Mean Representation Distance .png
│   ├── 🖼️ Mean Representation Distance.png
│   ├── 🖼️ Node Feature Variance Reduction.png
│   ├── 📄 Node_Feature_Variance_Reduction_Layers_Top10.csv
│   ├── 📊 Node_Feature_Variance_Reduction_Layers_Top10.xlsx
│   ├── 🖼️ Variance Reducation.png
│   └── 🖼️ output.png
├── 📁 results/
│   ├── 📁 .ipynb_checkpoints/
│   │   └── 📕 arXiv_Top-10_confusion_matrix-checkpoint.pdf
│   ├── 📕 DBLP_Top-10_confusion_matrix.pdf
│   ├── 📕 DBLP_Top-15_confusion_matrix.pdf
│   ├── 📕 DBLP_Top-20_confusion_matrix.pdf
│   ├── 📕 DBLP_Top-5_confusion_matrix.pdf
│   ├── 📊 DBLP_model_10_train_data.xlsx
│   ├── 📊 DBLP_model_15_train_data.xlsx
│   ├── 📊 DBLP_model_20_train_data.xlsx
│   ├── 📊 DBLP_model_5_train_data.xlsx
│   ├── 📊 DBLP_predict_results.xlsx
│   ├── 📕 Elsevier_Top-10_confusion_matrix.pdf
│   ├── 📕 Elsevier_Top-15_confusion_matrix.pdf
│   ├── 📕 Elsevier_Top-20_confusion_matrix.pdf
│   ├── 📕 Elsevier_Top-5_confusion_matrix.pdf
│   ├── 📊 Elsevier_model_10_train_data.xlsx
│   ├── 📊 Elsevier_model_15_train_data.xlsx
│   ├── 📊 Elsevier_model_20_train_data.xlsx
│   ├── 📊 Elsevier_model_5_train_data.xlsx
│   ├── 📊 Elsevier_predict_results.xlsx
│   ├── 📕 PubMed_Top-10_confusion_matrix.pdf
│   ├── 📕 PubMed_Top-15_confusion_matrix.pdf
│   ├── 📕 PubMed_Top-20_confusion_matrix.pdf
│   ├── 📕 PubMed_Top-5_confusion_matrix.pdf
│   ├── 📊 PubMed_model_10_train_data.xlsx
│   ├── 📊 PubMed_model_15_train_data.xlsx
│   ├── 📊 PubMed_model_20_train_data.xlsx
│   ├── 📊 PubMed_model_5_train_data.xlsx
│   ├── 📊 PubMed_predict_results.xlsx
│   ├── 📕 arXiv_Top-10_confusion_matrix.pdf
│   ├── 📕 arXiv_Top-15_confusion_matrix.pdf
│   ├── 📕 arXiv_Top-20_confusion_matrix.pdf
│   ├── 📕 arXiv_Top-5_confusion_matrix.pdf
│   ├── 📊 arXiv_model_10_train_data.xlsx
│   ├── 📊 arXiv_model_15_train_data.xlsx
│   ├── 📊 arXiv_model_20_train_data.xlsx
│   ├── 📊 arXiv_model_5_train_data.xlsx
│   └── 📊 arXiv_predict_results.xlsx
├── 📁 window based results/
│   ├── 📄 DBLP_10_adj.npy
│   ├── 📊 DBLP_10_model_10_train_data.xlsx
│   ├── 📊 DBLP_10_model_15_train_data.xlsx
│   ├── 📊 DBLP_10_model_20_train_data.xlsx
│   ├── 📊 DBLP_10_model_5_train_data.xlsx
│   ├── 📊 DBLP_10_predict_results.xlsx
│   ├── 📄 DBLP_15_adj.npy
│   ├── 📊 DBLP_15_model_10_train_data.xlsx
│   ├── 📊 DBLP_15_model_15_train_data.xlsx
│   ├── 📊 DBLP_15_model_20_train_data.xlsx
│   ├── 📊 DBLP_15_model_5_train_data.xlsx
│   ├── 📊 DBLP_15_predict_results.xlsx
│   ├── 📄 DBLP_25_adj.npy
│   ├── 📊 DBLP_25_model_10_train_data.xlsx
│   ├── 📊 DBLP_25_model_15_train_data.xlsx
│   ├── 📊 DBLP_25_model_20_train_data.xlsx
│   ├── 📊 DBLP_25_model_5_train_data.xlsx
│   ├── 📊 DBLP_25_predict_results.xlsx
│   ├── 📄 DBLP_30_adj.npy
│   ├── 📊 DBLP_30_model_10_train_data.xlsx
│   ├── 📊 DBLP_30_model_15_train_data.xlsx
│   ├── 📊 DBLP_30_model_20_train_data.xlsx
│   ├── 📊 DBLP_30_model_5_train_data.xlsx
│   ├── 📊 DBLP_30_predict_results.xlsx
│   ├── 📄 DBLP_5_adj.npy
│   ├── 📊 DBLP_5_model_10_train_data.xlsx
│   ├── 📊 DBLP_5_model_15_train_data.xlsx
│   ├── 📊 DBLP_5_model_20_train_data.xlsx
│   ├── 📊 DBLP_5_model_5_train_data.xlsx
│   ├── 📊 DBLP_5_predict_results.xlsx
│   ├── 📄 Elsevier_10_adj.npy
│   ├── 📊 Elsevier_10_model_10_train_data.xlsx
│   ├── 📊 Elsevier_10_model_15_train_data.xlsx
│   ├── 📊 Elsevier_10_model_20_train_data.xlsx
│   ├── 📊 Elsevier_10_model_5_train_data.xlsx
│   ├── 📊 Elsevier_10_predict_results.xlsx
│   ├── 📄 Elsevier_15_adj.npy
│   ├── 📊 Elsevier_15_model_10_train_data.xlsx
│   ├── 📊 Elsevier_15_model_15_train_data.xlsx
│   ├── 📊 Elsevier_15_model_20_train_data.xlsx
│   ├── 📊 Elsevier_15_model_5_train_data.xlsx
│   ├── 📊 Elsevier_15_predict_results.xlsx
│   ├── 📄 Elsevier_25_adj.npy
│   ├── 📊 Elsevier_25_model_10_train_data.xlsx
│   ├── 📊 Elsevier_25_model_15_train_data.xlsx
│   ├── 📊 Elsevier_25_model_20_train_data.xlsx
│   ├── 📊 Elsevier_25_model_5_train_data.xlsx
│   ├── 📊 Elsevier_25_predict_results.xlsx
│   ├── 📄 Elsevier_30_adj.npy
│   ├── 📊 Elsevier_30_model_10_train_data.xlsx
│   ├── 📊 Elsevier_30_model_15_train_data.xlsx
│   ├── 📊 Elsevier_30_model_20_train_data.xlsx
│   ├── 📊 Elsevier_30_model_5_train_data.xlsx
│   ├── 📊 Elsevier_30_predict_results.xlsx
│   ├── 📄 Elsevier_5_adj.npy
│   ├── 📊 Elsevier_5_model_10_train_data.xlsx
│   ├── 📊 Elsevier_5_model_15_train_data.xlsx
│   ├── 📊 Elsevier_5_model_20_train_data.xlsx
│   ├── 📊 Elsevier_5_model_5_train_data.xlsx
│   ├── 📊 Elsevier_5_predict_results.xlsx
│   ├── 📄 PubMed_10_adj.npy
│   ├── 📊 PubMed_10_model_10_train_data.xlsx
│   ├── 📊 PubMed_10_model_15_train_data.xlsx
│   ├── 📊 PubMed_10_model_20_train_data.xlsx
│   ├── 📊 PubMed_10_model_5_train_data.xlsx
│   ├── 📊 PubMed_10_predict_results.xlsx
│   ├── 📊 PubMed_15_model_10_train_data.xlsx
│   ├── 📊 PubMed_15_model_15_train_data.xlsx
│   ├── 📊 PubMed_15_model_20_train_data.xlsx
│   ├── 📊 PubMed_15_model_5_train_data.xlsx
│   ├── 📊 PubMed_15_predict_results.xlsx
│   ├── 📊 PubMed_25_model_10_train_data.xlsx
│   ├── 📊 PubMed_25_model_15_train_data.xlsx
│   ├── 📊 PubMed_25_model_20_train_data.xlsx
│   ├── 📊 PubMed_25_model_5_train_data.xlsx
│   ├── 📊 PubMed_25_predict_results.xlsx
│   ├── 📊 PubMed_30_model_10_train_data.xlsx
│   ├── 📊 PubMed_30_model_15_train_data.xlsx
│   ├── 📊 PubMed_30_model_20_train_data.xlsx
│   ├── 📊 PubMed_30_model_5_train_data.xlsx
│   ├── 📊 PubMed_30_predict_results.xlsx
│   ├── 📄 PubMed_5_adj.npy
│   ├── 📊 PubMed_5_model_10_train_data.xlsx
│   ├── 📊 PubMed_5_model_15_train_data.xlsx
│   ├── 📊 PubMed_5_model_20_train_data.xlsx
│   ├── 📊 PubMed_5_model_5_train_data.xlsx
│   ├── 📊 PubMed_5_predict_results.xlsx
│   ├── 📄 arXiv_10_adj.npy
│   ├── 📊 arXiv_10_model_10_train_data.xlsx
│   ├── 📊 arXiv_10_model_15_train_data.xlsx
│   ├── 📊 arXiv_10_model_20_train_data.xlsx
│   ├── 📊 arXiv_10_model_5_train_data.xlsx
│   ├── 📊 arXiv_10_predict_results.xlsx
│   ├── 📄 arXiv_15_adj.npy
│   ├── 📊 arXiv_15_model_10_train_data.xlsx
│   ├── 📊 arXiv_15_model_15_train_data.xlsx
│   ├── 📊 arXiv_15_model_20_train_data.xlsx
│   ├── 📊 arXiv_15_model_5_train_data.xlsx
│   ├── 📊 arXiv_15_predict_results.xlsx
│   ├── 📄 arXiv_25_adj.npy
│   ├── 📊 arXiv_25_model_10_train_data.xlsx
│   ├── 📊 arXiv_25_model_15_train_data.xlsx
│   ├── 📊 arXiv_25_model_20_train_data.xlsx
│   ├── 📊 arXiv_25_model_5_train_data.xlsx
│   ├── 📊 arXiv_25_predict_results.xlsx
│   ├── 📄 arXiv_30_adj.npy
│   ├── 📊 arXiv_30_model_10_train_data.xlsx
│   ├── 📊 arXiv_30_model_15_train_data.xlsx
│   ├── 📊 arXiv_30_model_20_train_data.xlsx
│   ├── 📊 arXiv_30_model_5_train_data.xlsx
│   ├── 📊 arXiv_30_predict_results.xlsx
│   ├── 📄 arXiv_5_adj.npy
│   ├── 📊 arXiv_5_model_10_train_data.xlsx
│   ├── 📊 arXiv_5_model_15_train_data.xlsx
│   ├── 📊 arXiv_5_model_20_train_data.xlsx
│   ├── 📊 arXiv_5_model_5_train_data.xlsx
│   └── 📊 arXiv_5_predict_results.xlsx
├── 🚫 .gitignore
├── 📓 GRCN-BERT.ipynb
├── 📄 ['arXiv', 'DBLP', 'Elsevier', 'PubMed']_adj.npy
├── 📄 arXiv_tokenize_sentences.txt
└── 📄 arXiv_word_list.txt
```

