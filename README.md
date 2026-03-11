# QA-DSA---31--MergeSort

/**
 * @param {number[]} nums
 * @return {number[]}
 */
var sortArray = function(nums) {
    if(nums.length <=1) return nums
    let mid = Math.floor(nums.length/2)
    let left=sortArray(nums.slice(0,mid))
    let right=sortArray(nums.slice(mid))
    
    return mergetwoArry(left,right)

};

//helper
function mergetwoArry(nums1,nums2){
    let nums3 = []
    let i = 0;
    let j = 0;
    while (i<nums1.length && j<nums2.length) {
        if (nums1[i]<nums2[j]) {
            nums3.push(nums1[i])
            i++
        } else {
            nums3.push(nums2[j])
            j++
        }
    }
    return [...nums3,...nums1.slice(i),...nums2.slice(j)]
}
