[BackBLAST.py](https://github.com/LeeBergstrand/BackBLAST-Gene-Cluster-Finder/wiki/BackBLAST.py) uses a graph based algorithm to confirm gene orthology. 

The algorithm steps:

1. BLAST forwards using gene cluster proteins as a BLAST query and the target proteome as the subject BLAST database.
2. Add High Score Pairs (HSPs) from the forward BLAST to the graph (subject and query proteins are nodes and BLAST scores are the edges).
3. BLAST backwards using all found proteins in the target proteome as a BLAST query and each of the proteomes for which the original gene cluster proteins are found as a subject BLAST database.
4. Add High Score Pairs (HSPs) from the backwards BLAST to the graph (subject and query proteins are nodes and BLAST scores are the edges).
5. For each forward BLAST HSP:
    1. Find query protein node.
    2. Travel to subject protein node.
    3. Record BLAST score of the reciprocal BLAST hit from subject protein to query protein.
    4. Loop through each subject protein reverse BLAST hit.
    5. If there is a reverse BLAST hit from the subject protein to another protein that has a greater BLAST score than the reciprocal hit to the query protein remove the forward BLAST HSP from the results.
6. Return filtered BLAST results.

Here is a visualization of the algorithm:

![BackBLAST Algorithm](https://private-user-images.githubusercontent.com/18713012/381830418-2b8690db-ffd5-4fe5-adc3-661c6a7515c2.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzY4MzM2MTUsIm5iZiI6MTczNjgzMzMxNSwicGF0aCI6Ii8xODcxMzAxMi8zODE4MzA0MTgtMmI4NjkwZGItZmZkNS00ZmU1LWFkYzMtNjYxYzZhNzUxNWMyLmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAxMTQlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMTE0VDA1NDE1NVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTRmOWM2ODMyMjlmMjRjNDRiYzI0MzRkZGVjZDZmMTYzNmE2OWYwYjRjYjg2ZGZhMTdjYTA5ZjU4NjRjN2FkNzcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0._Zn0HWRNK6News7h6oTw2r7_GnXWOjGk4wsuqBH6fS4)