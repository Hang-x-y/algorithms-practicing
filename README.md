//9.回文数
/*bool isPalindrome(int x) {
    int y=0;
    if(x<0||(x%10==0&&x!=0)){
        return 0;
    }
    while(x>y){
        y=y*10+x%10;
        x/=10;
    }
    return x==y||x==y/10;
}*/

//2.两数相加
/*struct ListNode* addTwoNumbers(struct ListNode* l1, struct ListNode* l2) {
    struct ListNode *head = NULL,*tail = NULL;
    int carry=0;
    while(l1||l2){
        int n1=l1 ? l1->val:0;
        int n2=l2 ? l2->val:0;
        int sum=n1+n2+carry;
        if(!head){
            head=tail=malloc(sizeof(struct ListNode));
            tail->val=sum%10;
            tail->next=NULL;
        }
        else{
            tail->next=malloc(sizeof(struct ListNode));
            tail->next->val=sum%10;
            tail=tail->next;
            tail->next=NULL;
        }
        carry=sum/10;
        if(l1){
            l1=l1->next;
        }
        if(l2){
            l2=l2->next;
        }
    }
    if(carry>0){
        tail->next=malloc(sizeof(struct ListNode));
        tail->next->val=carry;
        tail->next->next=NULL;
    }
    return head;
}*/

//15.三数之和
/*class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> res=new ArrayList<>();
        for(int i=0;i<nums.length;i++){
            if(i>0&&nums[i]==nums[i-1]) continue;
            int l=i+1,r=nums.length-1;
            int target=-nums[i];
            while(l<r){
                int sum=nums[l]+nums[r];
                if(sum==target){
                    res.add(Arrays.asList(nums[i],nums[l],nums[r]));
                    l++;
                    r--;
                    while(l<r&&nums[l]==nums[l-1]){
                        l++;
                    }
                    while(l<r&&nums[r]==nums[r+1]){
                        r--;
                    }
                }
                else if(sum<target){
                    l++;
                }
                else{
                    r--;
                }
            }
        }
        return res;
    }
}*/
