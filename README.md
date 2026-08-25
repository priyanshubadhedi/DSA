import java.util.*;

public class hello{

    public static int linearSearch(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) {
                return i;
            }
        }
        return -1;
    }
    public static void main(String[] args) {

        int[] sizes = {10000, 50000, 100000};

        for (int n : sizes) {

            int[] arr = new int[n];

            for (int i = 0; i < n; i++) {
                arr[i] = i;
            }

            // Worst case: target is at the end
            int target = n - 1;

            long start = System.nanoTime();

            linearSearch(arr, target);

            long end = System.nanoTime();

            long timeMicroseconds = (end - start) / 1000;

            System.out.println(
                "n = " + n +
                ", Time = " + timeMicroseconds + " microseconds"
            );
        }
    }
}
