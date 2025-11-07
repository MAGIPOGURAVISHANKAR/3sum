# 3sum
class Solution:  def threeSum(self,n):   n.sort();r=[]   for i in range(len(n)-2):    if i and n[i]==n[i-1]:continue    l,r1=i+1,len(n)-1    while l&lt;r1:     s=n[i]+n[l]+n[r1]     if s&lt;0:l+=1     elif s>0:r1-=1     else:r+=[[n[i],n[l],n[r1]]];l+=1;r1-=1     while l&lt;r1 and l>i+1 and n[l]==n[l-1]:l+=1   return r
