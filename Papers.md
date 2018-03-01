## Similarity Based Algorithms
_These papers rely on an audio-based similarity distance function_
* **Music recommendation from song sets** Using acoustic-based similarity measure, a model for each song set is built and the algorithm recommends new songs according to their distance from this model. 

* **Measuring playlist diversity for recommendation systems** For each song in the playlist we calculate a set of (acoustic) features, optimized for genre recognition, and represent the song as a single point in a multidimensional genre-space. Given the points for a set of songs, we fit an ellipsoid to the data, and then describe the diversity of the playlist by calculating the volume of the enclosing ellipsoid.Playlists tend to be less diverse than a genre.

* **Dynamic playlist generation based on skipping behavior** The seed song problem + immediate user feedback using audio-based similarity.Songs similar to skipped songs are removed, while songs similar to accepted ones are added to the playlist.

* **Accessing music collections via representative cluster prototypes in a hierarchical organization scheme** 
Structures the music using an unsupervised neural network algorithm that automatically organizes a given data set in a hierarchical manner: Growing Hierarchical Self-Organizing Map (GHSOM). Makes clusters and finds prototypical tracks for each cluster
* **Social playlists and bottleneck measurements: Exploiting musician social graphs using content-based dissimilarity and pairwise maximum flow values** to read


## Collaborative Filtering
_Consider playlists as users and tracks as items in the sense of a binary user-item_
_rating matrix. consider the set of already-selected tracks as the positive ratings. Then, solve the item recommendation_ _problem for example applying a nearest-neighbor approach_
* **Bayesian personalized ranking from implicit feedback** item recomendation + implicit feedback
* **Context-aware music recommendation based on latent topic sequential patterns** to read


## Frequent Pattern Mining
_The neighborhood-based method for playlist generation mentioned previously relies on_
_the co-occurrence of items in playlist, global patterns in the data_
_Association rules are often applied for shopping basket analysis problems and have the form A ,B, where both A and B are sets of items and the rule expresses “whenever A was bought, also the items in B were_
* **Mining association rules between sets of items in large databases** not music related
* **Mining sequential patterns**

_Markov models of order n-1 in which the transition probabilities are derived_
_from the track co-occurrences_
* **Automatic playlist composition in a dynamic music landscape** propose to train a trigram
model (n-grams with n = 3) on playlists made by DJs.
* **Playlist prediction via metric embedding** Latent Markov Embedding (LME) INTERESTING to reread
* **Context-aware music recommendation based on latent topic sequential patterns** mine sequential patterns of
latent topics based on the tags attached to the tracks to read


## Satistical Models
* **The natural language of playlists** evaluation procedure for playlist generation algorithms, we characterize playlist algorithms as generative models of strings of songs belonging to some unknown language. We then develop an efficient algorithm to learn an optimal combination of simple playlist algorithms.

* **Playlist prediction via metric embedding** The authors represent tracks as points in the Euclidean space and derive the transition probabilities based on the Euclidean distance. The coordinates of the track are learned using a likelihood maximization heuristic
* **Learning to embed songs and tags for playlist prediction** extension of the previous + tag info
probabilistic model for generating coherent playlists by embedding songs and social tags in a unified metric space. We show how the embedding can be learned from example playlists, providing the metric space with a probabilistic meaning for
song/song, song/tag, and tag/tag distances. 

* **Hypergraph models of playlist dialects** walks on a hypergraph. The weights of the edges are learned using the
L-BFGS-B algorithm
* **Statisticalmodels of music-listening sessions in social media** two models—the taste model and the session model—
are proposed. Both models select tracks based on distributions over tracks using latent
clusters that were obtained by applying latent Dirichlet allocation
* **Personalized text-based music retrieval** the latent clusters can also incorporate tag information, which allows the use of queries for specifying preferences.


## Case_Based Reasoning
_The general idea of case-based reasoning techniques is to exploit information about_
_problem settings (cases) encountered in the past to solve new problems_
* **Case-based sequential ordering of songs for playlist recommendation** The case base in their scenario consists of a set of playlists created by a user community. Within these playlists, frequent subsequences
(patterns) are identified. In contrast to typical case-based reasoning approaches, the
goal of their work is not to find the most similar playlists given some seed track, but
to find those considered to be the most “useful,” for example, in terms of diversity. The
elements of the retrieved playlists are then combined to generate a new playlist for a
given seed track.

## Discrete Optimization
_Given a set of tracks, their characteristics, and a set of explicitly specified_
_constraints capturing the desired characteristics, the goal is to create one arbitrary or_
_an optimal sequence of tracks that satisfies the constraints._

* **User-defined music sequence retrieval  && A network flowmodel for playlist generation** the problem is modeled as an integer linear program
* **combinatorial approach to content-based music selection** model the task as a constraint satisfaction problem (CSP) and apply the existing search algorithms to select sequences of tracks that satisfy various constraints,
in that case from a comparably small catalogue.

## Hybrid Techniques
_hybridization is often used to combine the advantages of different techniques and at the same time avoid the drawbacks of individual techniques_
* **Hybrid recommender systems: Survey and experiments** classification in seven categories for hybridization
* **The natural language of playlists** use a weighted hybridization approach—a mixture model—that
combines algorithms that rely on track similarity, track familiarity, and the uniform distribution.
* **AWeb recommender system for recommending, predicting and personalizing music playlists** combine a multicriteria kNN-based collaborative filtering algorithm with an ontologybased
item similarity approach.