git rev-parse [branch] : show SHA-1 of specified branch

git log A..B : show commits reachable by B which are not reachable by A
also written as [git log ^A B], and [git log B --not A]

git log B..A : show commits not in B but in A