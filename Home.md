# Lists:
#=========


add element to list: lst.append()

remove element from list at index position x: lst.pop(x)

concatenate 2 lists: [1,2,3]+[4,5,6]

repeat list 2 times: [1,2,3]*2

concatenate lists: lst1.extend(lst2)

split string separated by spaces to list of numbers: [int(i) for i in input().split(" ")]

list of numbers to string separated by spaces: ' '.join([str(i) for i in lst])

A[i:j]  slice j-i elements A[i], A[i+1], ..., A[j-1].A

A[i:j:-1]  slice i-j elements A[i], A[i-1], ..., A[j+1] (that is, changing the order of the elements).

A[i:j:k]  cut with the step k: A[i], A[i+k], A[i+2*k],... . If the value of k<0, the elements come in the opposite 
order.

index of the first occurrence of element x in the list: lst.index(x)

count the number of occurences of element x in list: lst.count(x)

# Sets:
#==========

Only immutable data types can be elements of a set(number, string, tuple).
They are unordered.

remove element x of set (will throw error if not there): st.remove(x)

discard element x of set (no error if not there): st.discard(x)

remove random element of set: st.pop()

concatenate sets A and B: A.union(B)

add elements of B to A: A.update(B)

find common elements between sets A and B: A.intersection(B)

what does A have that set B doesn't: A.difference(B)

elements that belong to A OR to B: A.symmetric_difference(B)

checks if A is subset of B: A.issubset(B)

checks if A is superset of B: A.issuperset(B)


# Dictionaries
#==============

Keys can be any immutable type (str, real numbers, tuples)

alternative way to create dictionary: dict(A='a', B='b')
