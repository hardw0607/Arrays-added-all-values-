# Arrays-added-all-values-
import java.util.Arrays;

public class ArrayBasics {
    public static void main(String[] args) {
        int[] arr = {5, 2, 8, 1, 9};

        // Print all
        System.out.println("Array: " + Arrays.toString(arr));

        // Sum
        int sum = 0;
        for (int x : arr) sum += x;
        System.out.println("Sum: " + sum);

        // Max
        int max = arr[0];
        for (int i = 1; i < arr.length; i++)
            if (arr[i] > max) max = arr[i];
        System.out.println("Max: " + max);

        // Min
        int min = arr[0];
        for (int i = 1; i < arr.length; i++)
            if (arr[i] < min) min = arr[i];
        System.out.println("Min: " + min);

        // Average
        double avg = (double) sum / arr.length;
        System.out.println("Average: " + avg);

        // Reverse
        int left = 0, right = arr.length - 1;
        while (left < right) {
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;
            left++; right--;
        }
        System.out.println("Reversed: " + Arrays.toString(arr));
    }
}
