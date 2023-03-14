# 123
666
## 456
999
### 注意

新生
* `abbc`
_ppaa_
****jjkkll****

***
#include <stdio.h>
int head,e[100],ne[100],idx;
void init(void){
  head = -1;
  idx = 0;
}
void h(int u){
  e[idx] = u;
  ne[idx] = head;
  head = idx++;
}
void r(int u){
  ne[u] = ne[ne[u]];
}
void c(int k,int x){
  e[idx] = x;
  ne[idx] = ne[k];
  ne[k] = idx++;
}
int main(void){
  int m,k,x;
  char op;
  scanf("%d",&m);
  init();
  while(m--){
    scanf("%c",&op);
    if(op == 'H'){
      scanf("%d",&x);
      h(x);
    }
    else if(op == 'D'){
      scanf("%d",&k);
      if(!k) head = ne[head];
      r(k-1);
    }
    else {
      scanf("%d%d",&k,&x);
      c(k-1,x);
    }
  }
  for(int i = head;i!=-1;i = ne[i])
    printf("%d ",e[i]);
  return 0;
}

***
