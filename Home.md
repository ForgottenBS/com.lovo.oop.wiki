Welcome to the com.lovo.oop wiki!
#1.java总结
##1.1排序
###选择排序
        public static void selectSort(int[]arr){
                int length = arr.length;
                for(int i=0;i<length-1;i++){
                         int min=i;
                         for(int j=i-1;j<length;j++){
                                 if(arr[min]>arr[j]{
                                         min=j;
                          }
                }
                 if(min!=i){
                      swap(arr,i,min);
                  }
                
                 }
            }

###冒泡排序 
          //规律外层循环减一，内层循环减一减i
          public static void maopao(int[]arr){
              int length =arr.length;        
              int temp;
              for(int i=0;i<length-1;i++){
                 for(int j=0;j<length-1-i;j++){
                    if(temp[j]>temp[j+1]){
                      arr[j+1]=arr[j]; 
                      temp[j]=arr[j];
                      temp[j]=arr[j+1]                            
                     }
                  }
               }
           }
###插入排序
	public static void insertSort(int[] arr){
		int i,j;
		int insert;
		for(i=1; i<arr.length; i++){
			insert = arr[i];
			j = i - 1;
			while(j >= 0 && insert < arr[j]){
				arr[j+1] = arr[j];
				j --;
			}
			arr[j+1] = insert;
		}
	  
	}
***
##1.2休眠
               try{
                   //线程，让线程停止1.5秒
                    //由于这个线程需要捕获
     Thread.sleep(1500);
     }catch (InterputionException e){
     }
***
##1.3随机数
####类型1
	import java.util.Random;   //导入随机数文件包
	
	public class Ranadd {
	
	public static void main(String[] args) {
	
	int x,y;
	
	Random ne=new Random();  //实例化一个random的对象ne
	
	x=ne.nextInt(291)+10;    ///开始为两变量赋随机值
	
	y=ne.nextInt(291)+10;
	
	System.out.println(x+"+"+y+"="+(x+y));
	
	}
	
	}
####类型2
    //maxDamage为最大伤害值 minDamage为最小伤害值
	public int myRandom(){
		Random r = new Random();  //实例化一个random的对象r
		int n = r.nextInt(this.maxDamage) % (this.maxDamage - this.minDamage + 1) + this.minDamage;
     //例如：最小值为3  最大值为9  （this.maxDamage)的值为【3,9）取模(this.maxDamage - this.minDamage + 1)的值为【0,8）加上this.minDamage的值为【3,9】
		return n;
		
	}
####例子
      n=2
      sum =n++ + ++n - --n + n++ - n--
          = 2  +  4  -  3  +  3  -  4

n=3 sum=2

总结：++ --在后面 后面用；++ --在前面 现在用