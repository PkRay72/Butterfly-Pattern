# Butterfly-Pattern

import java.util.Scanner;

class GFG {
    public static void main (String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        
        // Total number of rows in the butterfly pattern is 2*n - 1
        int totalRows = 2 * n - 1;
        
        for (int i = 1; i <= totalRows; i++) {
            // Determine the actual number of stars for the current row level
            int stars = (i <= n) ? i : (2 * n - i);
            
            // 1. Print left wing stars
            for (int j = 1; j <= stars; j++) {
                System.out.print("*");
            }
            
            // 2. Print spaces between the wings
            int spaces = 2 * (n - stars) - 1;
            for (int j = 1; j <= spaces; j++) {
                System.out.print(" ");
            }
            
            // 3. Print right wing stars (avoid duplicating the center star on the middle row)
            int rightStars = (stars == n) ? stars - 1 : stars;
            for (int j = 1; j <= rightStars; j++) {
                System.out.print("*");
            }
            
            // Move to the next line
            System.out.println();
        }
        
        sc.close();
    }
}
