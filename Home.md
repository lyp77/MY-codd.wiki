package empire;
import java.util.Arrays;
public class empire_2 {
public static void main(String[] args){
	empire_2 sellOf=new empire_2();
	System.out.println("so,what do you need");
	int temp=0;
	int[] numbers= sellOf.Count(8);
	for(int i=0;i<numbers.length-1;i++){
	for(int j=0;j<numbers.length-1-i;i++){
	if(numbers[j]<numbers[j+1])
	{
	temp=numbers[j];
	numbers[j]=numbers[j+1];
	numbers[j+1]=temp;
	}	
	}
	}System.out.println(Arrays.toString(numbers));
}
public int[] Count(int length){
	int[] numbers=new int[length];
	for(int a=0;a<numbers.length;a++){
	numbers[a]=(int)(Math.random()*100);	
	}
	return numbers; 
} 
}
