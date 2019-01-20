이 세줄을 추가해서 scanf/printf 만큼 빠르게 cin/cout 사용가능
```c
ios_base::sync_with_stdio(false);
cin.tie(NULL);
cout.tie(NULL);
```