<center><b><font size=6>Traversal</font></b></center>



### 1. Storage Structures

___

​	An **Adjacency List** maintains, for each vertex, a list of all edges leaving that vertex.

```c++
class adjacencyList
{
    private:
        int vertexSize;
        vector<pair<int,int>> *graph;
    public:
        adjacencyList(int vertexSize):
        vertexSize(vertexSize),graph(new vector<pair<int,int>>[vertexSize]){}
        void add_edge(int from,int to,int weight)
        {
            graph[from].emplace_back(to,weight);
        }
        template <typename accessFunction>
        void traverse(int vertex,accessFunction access)
        {
            for(auto &[to,weight]:graph[vertex])
            {
                access(to,weight);
            }
        }
};
```

​	It can also be implemented using static linked lists.

```c++
class linkedAdjacencyList
{
    private:
        struct node
        {
            int to,next;
            long long weight;
        }*edge;
        int *head,edgeCount=0;
    public:
        linkedAdjacencyList(int vertexSize,int edgeSize):
        edge(new node[edgeSize]),head(new int[vertexSize])
        {
            memset(head,-1,sizeof(int)*vertexSize);
        }
        void add_edge(int from,int to,long long weight)
        {
            edge[edgeCount]={to,head[from],weight};
            head[from]=edgeCount++;
        }
        template <typename accessFunction>
        void traverse(int vertex,accessFunction access)
        {
            for(int i=head[vertex];i!=-1;i=edge[i].next)
            {
                access(edge[i].to,edge[i].weight);
            }
        }
};
```



### 2. Topological Sorting

___

​	Let $G=(V,E)$ be a directed graph with $|V|=n$. A **Topological Ordering** of $G$ is a bijection $\sigma: V \to \{1,2,\ldots,n\}$ such that $\sigma(x)<\sigma(y)$ for every edge $(x,y)\in E$. A directed graph is acyclic if and only if it admits a topological ordering.

​	In practice, such an ordering is obtained as a sequence of vertices by **Kahn's Algorithm**, which maintains the in-degree of every vertex and a set $S$ of vertices with in-degree $0$. It repeatedly removes an arbitrary vertex $x$ from $S$, appends it to the sequence, and deletes all edges $(x,y)$ leaving $x$. Any $y$ whose in-degree becomes $0$ joins $S$, and the process stops when $S$ is empty. If the resulting sequence contains fewer than $n$ vertices, then $G$ contains a cycle.

```c++
// O(n+m)
int* topological_sort(linkedAdjacencyList &graph)
{
    int* indegree=new int[vertexSize]();
    for(int i=0;i<vertexSize;i++)
    {
        graph.traverse(i,[&](int to,long long)
        {
            indegree[to]++;
        });
    }
    queue<int> q;
    for(int i=0;i<vertexSize;i++)
    {
        if(indegree[i]==0)
        {
            q.push(i);
        }
    }
    int cnt=0,*order=new int[vertexSize];
    while(!q.empty())
    {
        int current=q.front();q.pop();
        order[cnt++]=current;
        graph.traverse(current,[&](int to,long long)
        {
            if(--indegree[to]==0)
            {
                q.push(to);
            }
        });
    }
    delete[] indegree;
    if(cnt!=vertexSize)
    {
        delete[] order;
        return nullptr;
    }
    return order;
}
```

​	Define the reachability relation on a directed acyclic graph $G=(V,E)$ by $x\preceq y\Leftrightarrow\exist\mathop{\mathrm{path}}(x,y)$. Then $(V,\preceq)$ forms a partially ordered set, and a topological ordering is precisely a linear extension of this poset i.e. a total order $\leqslant$ satisfying $x\leqslant y\Leftarrow x\preceq y$. The topological ordering is unique if and only if $\preceq$ is itself a total order. Equivalently, $G$ contains a directed path that visits every vertex exactly once, that is, a **Hamiltonian path**.
