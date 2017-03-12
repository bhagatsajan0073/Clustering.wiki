## 1. K nearest neighbor search 
## 2. 1 nearest neighbor search
## 3. Document representation in nearest neighbor searching 

     Solution: 
      Document in nearest neighbor search is represented by the bag of words with each words have their 
      respective frequency.
     
     Problem :
      Most common words like ( the, a, is, have etc.) will occurs very frequently in the documents and have 
      more weights for deciding the relevance of the document 

        Solution : 
         To overcome the problem above he have the TF-IDF(Term Frequency Inverse Document Frequency) concept 
         which assigns the weights to the different words as per their frequency in the Document.

## 4. TF-IDF Representation
      
       Emphasize on important words 
       
       1. Appears frequently in document (common locally) 
              
                 Term Frequency = Frequency of Words in Document / Word Count 

       2. Appears rarely in the corpus (rare globally)

                 Inverse Document Frequency = Log(# of docs/(1 + # of docs having the words))

       Trade off: local frequency vs. global rarity

       TF-IDF = tf * idf 

## 5. Distance Matrices 

      Defining Notion of closest

       In 1D, just Euclidean distance:
         distance(xi,xq) = |xi-xq| 
       
       In Multiple Directions : 
         Scaled Euclidean distance
            distance(xi, xq) =sqrt( a1(xi[1]-xq[1])^2 + … + ad(xi[d]-xq[d])^2)

        a1,a2,a3 ... a nth are the weights associated with the different features.


## 6. Distance Matrices : Cosine similarity

        dot product of vector A and Vector B = Magnitude(A) X Magnitude(B) Cos(Q)
        Q = Angle between Vector A and Vector B

        similarity=Cos(Q) = A.B/|A||B|

        Depending on Value of Cos(Q) 
        1. Cos(Q) is ~ 1  i.e. Q=0 both the documents are similar to each other 
        2. Cos(Q) is ~ 0  i.e  Q=90 degree. documents are not similar to each other

       Distance = 1 - similarity

       Lower the value of distance between two documents higher will the similarity between them.