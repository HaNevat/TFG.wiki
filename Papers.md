## Similarity Based Algorithms
* **Music recommendation from song sets** The coherence of the tracks is a typical quality criterion for playlists
* **Measuring playlist diversity for recommendation systems** 

_The core of any similaritybased_
_approach is its distance function, which characterizes the closeness of two tracks._
_How the distance function is actually designed depends on the available data, which_
_could include the raw audio signal along with the features that can be derived from it,_
_but also metadata, such as the artists, the genres, playcounts, or ratings. Applied_
_distances papers:_
* **Dynamic playlist generation based on skipping
behavior**

_One way to reduce the computational complexity is to rely only on artist similarities:_
* **Accessing music collections via representative cluster prototypes in a hierarchical organization scheme**
* **Social playlists and bottleneck measurements: Exploiting musician social graphs using content-based dissimilarity and pairwise maximum flow values**


## Collaborative Filtering
_A different way of applying collaborative filtering techniques for playlist generation_
_is to consider playlists as users and tracks as items in the sense of a binary user-item_
_rating matrix. The idea is that when we are given a playlist that currently is being_
_constructed, we consider the set of already-selected tracks as the positive ratings. Then,_
_we can for example apply a nearest-neighbor approach and look for similar playlists_
_that contain some of these tracks_
* **Bayesian personalized ranking from implicit feedback**
* **Context-aware music recommendation based on latent topic sequential patterns**


## Frequent Pattern Mining
_The neighborhood-based method for playlist generation mentioned previously relies on_
_the co-occurrence of items in playlist, global patterns in the data_
_Association rules are often applied for shopping basket analysis problems and have the form A ,B, where both A and B are sets of items and the rule expresses “whenever A was bought, also the items in B were_
* **Mining association rules between sets of items in large databases**
* **Mining sequential patterns**

_Markov models of order n-1 in which the transition probabilities are derived_
_from the track co-occurrences_
* **Automatic playlist composition in a dynamic music landscape** propose to train a trigram
model (n-grams with n = 3) on playlists made by DJs.
* **Playlist prediction via metric embedding** bigram model smoothed with the Witten-Bell discounting in a comparative evaluation
* **Context-aware music recommendation based on latent topic sequential patterns** mine sequential patterns of
latent topics based on the tags attached to the tracks


## Satistical Models
* **The natural language of playlists** Compare Markov models based on a uniform distribution, artist popularity,
tags, and the audio signal. The experiments show that artist popularity leads to the
best results in terms of the average log-likelihood measure
* **Playlist prediction via metric embedding** The authors represent tracks as points in the Euclidean space and derive the transition probabilities based on the Euclidean distance. The coordinates of the track are
learned using a likelihood maximization heuristic
* **Learning to embed songs and tags for playlist prediction** extension of the previous + tag info
* **Hypergraph models of playlist dialects** walks on a hypergraph. The weights of the edges are learned using the
L-BFGS-B algorithm
* **Statisticalmodels of music-listening sessions in social media** two models—the taste model and the session model—
are proposed. Both models select tracks based on distributions over tracks using latent
clusters that were obtained by applying latent Dirichlet allocation
* **Personalized text-based music retrieval** the latent clusters can also incorporate tag information, which allows the use of queries for specifying preferences.


## Case_Based Reasoning

## Discrete Optimization

## Hybrid Techniques