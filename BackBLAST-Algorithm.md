BackBLAST.py uses graph based algorithm to confirm gene orthology. 

The algorithm steps:

1. BLAST forwards using gene cluster proteins as a BLAST query and the target proteome as the subject BLAST database.
2. Add High Score Pairs (HSPs) from the forward BLAST to the graph (subject and query proteins are nodes and BLAST scores are the edges).
3. BLAST backwards using all found proteins in the target proteome as a BLAST query and each of the proteomes for which the original gene cluster proteins are found as a subject BLAST database.
4. Add High Score Pairs (HSPs) from the backwards BLAST to the graph (subject and query proteins are nodes and BLAST scores are the edges).
5. For each original gene cluster protein node in the HSP graph, travel from 

![BackBLAST Algorithm] (https://raw.githubusercontent.com/LeeBergstrand/BackBLAST-Gene-Cluster-Finder/master/BackBLAST-Algorithm.gif)