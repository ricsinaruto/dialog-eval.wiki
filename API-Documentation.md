# Class Diagram
<a><img src="https://github.com/ricsinaruto/dialog-eval/blob/master/docs/class_diagram.png" align="top" height="500" ></a>

## Config
Contains all arguments used in the program. You can set them here or provide them as command line arguments.
### Variables
* **data_dir**: Relative path to a directory containing your dataset.
* **output_dir**: Relative path to a directory where output files will be saved.
* **load_config**: Relative path to load config from file, or *None* if you don't want to load a config.
* **filter_split**: On which split of the data to work (full, train, dev, test).
* **cluster_type**: Which clustering type to use (identity, avg_embedding, sent2vec).
* **source_clusters**: If you use kmeans you have to provide the number of clusters for source data.
* **target_clusters**: If you use kmeans you have to provide the number of clusters for target data.
* **unique**: For the avg_embedding and sent2vec methods you can specify whether the clustering should run on only the unique set of sentences, instead of the whole corpus.
* **vocab_size**: For avg_embedding if no vocab file is provided, this number is used to build the vocab.
* **filter_type**: Which side's entropy should the filtering consider (source, target, both).
* **min_cluster_size**: Clusters with fewer elements won't be filtered.
* **threshold**: Clusters/utterances with higher entropy will be filtered.
* **clustering_method**: Whether to use kmeans or mean shift.
* **bandwidth**: Mean shift bandwidth (radius).
* **use_faiss**: Whether to use faiss for kmeans, which runs on the GPU.
* **max_avg_length**: Clusters with higher average sentence length will not be filtered.
* **max_medoid_length**: Clusters with longer medoids won't be filtered.
* **project_path**: Store the absolute path to the repo.

### save()
Saves itself to the output directory.
### load()
Loads itself from the load_config path.

## filter_problem.DataPoint
A simple class that handles a string example (utterance).
### Variables
* **index**: Number of the line in the file from which this sentence was read.
* **string**: The utterance.
* **cluster_index**: The index of the cluster in which this DataPoint resides.

### __init__(string, index)
Initialize a DataPoint object with index and string as specified above.

## Cluster
A class that handles one cluster (containing multiple DataPoints).
### Variables
* **medoid**: A DataPoint object which is also the center of this cluster.
* **elements**: List of DataPoint objects.
* **targets**: List of DataPoint objects which are paired with elements.
* **entropy**: Entropy of this cluster.
* **index**: Index of this cluster.

### __init__(medoid)
Initialize the cluster with a medoid as specified above.

### add_element(element)
Add a DataPoint object to elements.

### add_target(target)
Add a DataPoint object to targets.

## FilterProblem
The abstract class which defines most functions for filtering a dataset. Subclasses should just implement the clustering function.

### Variables
* **DataPointClass**: A property which returns a reference to the DataPoint class. This is useful if subclasses want to define their own DataPoint classes.
* **ClusterClass**: A property which returns a reference to the Cluster class. This is useful if subclasses want to define their own Cluster classes.
* **config**: A Config instance.
* **tag**: Same as Config.filter_split.
* **threshold**: Same as Config.threshold.
* **max_avg_length**: Same as Config.max_avg_length.
* **min_cluster_size**: Same as Config.min_cluster_size.
* **unique**: Same as Config.unique.
* **project_path**: Absoulet path to the repo.
* **output_dir**: Absolute path to the output directory.
* **input_dir**: Absoulet path to the data directory.
* **type**: Same as Config.filter_type.
* **clusters**: Dictionary containing a separate list of clusters for source and target data.
* **data_points**: Dictionary containing a separate list of DataPoints for source and target data.
* **num_clusters**: Dictionary containing the number of source and target clusters.
* **line_counts**: Dictionary containing the number of lines for the different splits.

### __init__(config)
Initialize all variables with a Config instance.

### build(tag)
Counts the number of lines for all splits and build a unified *full* file containing all splits, which is saved to the input directory.

### run()
Main function which runs the clustering/filtering process. First it checks whether cluster files are already present, because then it doesn't redo the clustering.

### read_inputs(tag)
This is the first function in the pipeline, which reads the dataset and stores it in DataPoint objects.

### load_clusters(source_path, target_path)
Loads both source and target clusters from the given paths.

### clustering(tag)
The clustering itself, subclasses have to implement this.

### get_filtered_indices(tag)
Calculate the entropy of each cluster and based on the entropy threshold compute a list containing the clusters that should be filtered out.  
**returns**: List of indices of clusters that should be filtered.

### filtering()
Main filtering function. Creates files in which filtering output will be saved, and calls all other functions.

### save_filtered_data(source_indices, target_indices, file_dict)
Filters the data based on the provided indices and then saves it accordingly to the splits.  
**source_indices**: The indices of source clusters that should be filtered.  
**target_indices**: The indices of target clusters that should be filtered.  
**file_dict**: A dictionary containing all output files.

### save_clusters(tag)
After clustering the clusters and their elements are saved to the output directory for later reuse.

### open_6_files()
Opens output files for the different splits.
**returns**: A list of 6 file objects.

## Identity
The simplest version of clustering, where only identical sentences get in one cluster. Basically filtering at the sentence level.

### clustering(tag)
Builds the cluster objects based on the data, and assigns elements and targets to them.

## semantic_clustering.DataPoint
A subclass of the original DataPoint object, which is used in semantic clustering problems.

### Variables
* **meaning_vector**: The vector representation of the sentence.

### __init__(string, index, meaning_vector)
Calls the super of the parent class, and additionally stores the given meaning_vector.

## SemanticClustering
An abstract subclass of FilterProblem. This is the parent class for all clustering-based algorithms.

### Variables
* **DataPointClass**: The original is redefined to use it's own DataPoint class.
* **unique_data**: Dictionary containing lists of DataPoints separately for source and target data. Only used when clustering unique utterances.

### clustering(tag)
Does the clustering and fills the lists of clusters.

### read_inputs(tag)
Overrides the original by adding the reading of sentence vectors from files. If the files are not found it calls the subclass specific embedding generator.

### generate_embeddings(tag)
Generate a vector for each sentence in the data, should be implemented by subclass.

### calculate_centroids(tag)
Runs either mean shift or kmeans to determine the centroids of clusters in the data.  
**returns**: The centroid objects.

## AverageWordEmbedding
Subclass of SemanticClustering, where the meaning vector of the sentence is created by the weighted average of the word vectors.

### download_fasttext()
Downloads FastText word embeddings in the input dir.

### get_vocab(vocab_path)
Builds a vocab based on the data and saves it to the given path.

### get_fast_text_embeddings()
Goes through the vocab and the FastText embeddings, and saves to vocab.npy only the embeddings of the words which are in the vocab.

### generate_embeddings(tag, vector_path)
If a file containing the word vectors is not found then it runs the above functions, otherwise, it loads the vectors and calculates the average word embedding for each sentence in the data and saves this to the given path.

## Sent2vec
Subclass of SemanticClustering where the sentence representations are computed with [Sent2Vec](https://github.com/epfml/sent2vec). Currently it only works if sentence embeddings are provided in the input directory.

### generate_embeddings(tag, vector_path)
Currently this only prints that sentence embeddings were not found and then exists the program since it can't continue without them.