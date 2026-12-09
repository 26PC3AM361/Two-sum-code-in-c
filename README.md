#include <stdio.h>

// Finds two numbers in nums that add up to target and prints their indices
void twoSum(int nums[], int size, int target) {
    for (int i = 0; i < size; i++) {
        for (int j = i + 1; j < size; j++) {
            if (nums[i] + nums[j] == target) {
                printf("Indices found: [%d, %d] (Values: %d + %d = %d)\n", 
                       i, j, nums[i], nums[j], target);
                return;
            }
        }
    }
    printf("No two numbers add up to %d.\n", target);
}

int main() {
    int nums[] = {2, 7, 11, 15};
    int target = 9;
    int size = sizeof(nums) / sizeof(nums[0]);

    twoSum(nums, size, target);

    return 0;
}
