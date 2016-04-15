    `//动态分配一个int指针
	int* pointer = (int*)malloc(sizeof(int*));
	int m = 10;
	//已知第二维
	char (*a)[N];//a是指向二维数组的指针
	a = (char(*)[N])malloc(sizeof(char*)*m);
	free(a);`  

    `//已知第一维
	char* b[M];//是指针的数组，大小为M 
	for(int i = 0; i < M; ++i){
		b[i] = (char*)malloc(sizeof(char)*n);
	}
	for(int i = 0; i < M; ++i){
		free(b[i]);
	}`  

    `//第一维、第二维均未知
	char** a;
	for(int i = 0; i < m; ++i){
		a[i] = (char*)malloc(sizeof(char)*n);
	}
	for(int i = 0; i < m; ++i){
		free(c[i]);
	}`