\begin{table}[]
\begin{tabular}{lll}
column name      & data type & details                   \\
id               & integer   & not null, primary key     \\
username         & string    & not null, indexed, unique \\
email            & string    & not null, indexed, unique \\
password\_digest & string    & not null                  \\
created\_at      & datetime  & not null                  \\
updated\_at      & datetime  & not null                 
\end{tabular}
\end{table}