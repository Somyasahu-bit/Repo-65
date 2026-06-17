# Repo-65
Rotate an array by k elements (right rotate)
import java.util.Arrays;
import java.util.Scanner;
public class Circle {
    public void reverse(int [] arr,int l,int r){
        while(l<r){
            int temp=arr[l];
            arr[l]=arr[r];
            arr[r]=temp;
            l++;
            r--;
        }
    }
    public void rotate(int[] nums,int k){
        int n=nums.length;
        k=k%n;
        reverse(nums,0,n-k-1);
        reverse(nums,n-k,n-1);
        reverse(nums,0,n-1);
    }
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    int[] nums = {1, 2, 3, 4, 5, 6, 7};
    Circle c = new Circle();
    c.rotate(nums, 2);
    System.out.println(Arrays.toString(nums));
}
}
