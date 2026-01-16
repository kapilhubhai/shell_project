#include"h.h"
typedef struct hist
{
int i;
char n[128];
struct hist *next;

    }h;
 
static h *head=NULL;
 h * tail=NULL;

void dir(char **args)
{
    if(strcmp(args[1],"<")==0){
        if(fork()==0){
int fd=open(args[2],O_RDONLY);
dup2(fd,0);
close(fd);
args[1]=NULL;
args[2]=NULL;
int n=execvp(args[0],args);
if(n<0){
    perror("execvp");
    exit(0);
}
exit(1);
    }
    else
        wait(0);
    }
    else if(strcmp(args[1],">")==0)
    {     
        if(fork()==0){
 int fd=open(args[2],O_WRONLY|O_CREAT|O_TRUNC,0644);
 dup2(fd,1);
 close(fd);
 args[1]=NULL;
 args[2]=NULL;
int n= execvp(args[0],args);
if(n<0)
{perror("execvp");
exit(0);}
 exit(1);
 }
 else{
     wait(0);
 }

}
        }



    void check(char **args)
    {//internal part
        int f=1;
        if(!(strcmp(args[0],"quit")))
        {f=0;
            exit(0);
            }
            if(!(strcmp(args[0],"cd")))
          {f=0;
           chdir(args[1]);
           }
           if(!(strcmp(args[0],"ppid")))
         {f=0;
               printf("%d\n",getppid());
              }
              if(!(strcmp(args[0],"pid")))
                  {
                      f=0;
                      printf("%d\n",getpid());
                  }
                  if(!(strcmp(args[0],"hist")))
                  {
                          f=0;
                          h *new=head;
                          while(new)
                          {
                     printf("%d %s\n",new->i,new->n);
               new=new->next;
                              }
                      }
            if(f)//external part
            {
                if(fork()==0)
                {
               int n= execvp(args[0],args);
               if(n<0){
                   perror("execvp");
                   exit(0);
               }
                }
                else
                {
                    wait(0);}

                }
        }
        ///i
        void pip(char **args1,char **args2)
        {
            int p[2];
            pipe(p);
            if(fork()==0)
            {
                close(p[0]);
                close(1);
                dup(p[1]);
                execvp(args1[0],args1);
            }
            else
            {
                if(fork()==0)
                {
                    close(p[1]);
                    dup2(p[0],0);
                    execvp(args2[0],args2);
                }
                else
                {
                    close(p[0]);
                    close(p[1]);
                    wait(0);
                    wait(0);
                }
            }
        }

            
void main(int argc , char **argv )
{
 char C[128];
 int T=1;
 int flag=0;
while(1){
    flag=0;
printf("<%d username> ",T);
scanf(" %[^\n]",C);

///////////////   SLL   ////////////////////
      if(C[0]!='\n'){
  h *new=malloc(sizeof(h));
  if(head==NULL){
new->i=T;
strcpy(new->n,C);
new->next=head;
head=new;
tail=new;
      }
      else
      {
new->i=T;
strcpy(new->n,C);
tail->next=new;
new->next=NULL;
tail=new;
      }
    if(T>10)
    {
        h *old=head;
        head=old->next;
        free(old);
        }
  }
  ////////////////////////////////
T++;

char *args[64];
char *args2[64];
int end=0;
int start=0;
int in=0;
char temp[50];
int len=0;
 int nlen=0;
 int nk=0;
 int size;
bzero(args,sizeof(char *)*64);
bzero(args2,sizeof(char *)*64);
int k=0;
int left_side=1;
int red=0;
int der=0;
while(C[in])///start here
{
//der=0;
    flag=1;
while(C[in]!=' '&&C[in]!=';'&&C[in]!='|'&&C[in]!='\0')
{
if(C[in]=='<'||C[in]=='>') red=1;
in++;
}
    char sa=C[in];
    end=in-1;
size=end-start+1;
if(left_side)
    args[len]=malloc(sizeof(char)*size+1);
    else
        args2[nlen]=malloc(sizeof(char)*size+1);

while(start<=end)
{
    if(left_side){
    //if(C[start]!='<'&&C[start]!='>')
args[len][k++]=C[start];}
else{
  // if(C[start]!='<'&&C[start]!='>')
    args2[nlen][nk++]=C[start];
}
start++;
}


if(left_side){
    args[len][k]='\0';
    len++;
    k=0;}
    else{
        args2[nlen][nk]='\0';
        nlen++;
        nk=0;
       }
       ///problem here
if(sa==';')
{
    if(left_side)
{args[len]=NULL;
check(args);
len=0;
}
else{
args2[nlen]=NULL;
check(args2);
nlen=0;
}
if(C[in]==';')
{
    in++;
    start=in;
}
flag=0;
    }
    if(sa=='|')
    {
        args[--len]=NULL;
        in++;
        start=in;
  left_side=0;
  if(C[in]==' ')
     {
         in++;
         start=in;

     }
  continue;

    }
    if(sa==' ')
    {
          in++;
          start=in;
                continue;
                  

        }
 }
if(flag&&left_side){
    if(red){
        args[++len]=NULL;
       dir(args);
       red=0;
    }
        else{
args[len]=NULL;
check(args);}
}

if(!left_side){
    args2[nlen]=NULL;
    args[len]=NULL;
  pip(args,args2);

}





}///while(1)
}///end
