# Valid-Palindrome
s=input("Enter a string:")
r=""
for i in s:
    if i.isalnum():
        r+=i.lower()
left=0
right=len(r)-1
flag=True
while left<right:
    if r[left]!=r[right]:
        flag=False
        break
    left+=1
    right-=1
print(flag)
