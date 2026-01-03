# insertion-and-bubble-sort

def getalist():
    a=""
    list1=[]
    while True:   
        a=input("add some items to the list, type \"/\" to stop")
        if a.isalpha() == True:
            list1.append(a)
        elif a=="/":
            break
        else:
            print("invalid input, re-enter")
    return list1


def getnlist():
    n=0
    list1=[]
    while True:   
        n=input("add some items to the list, type \"/\" to stop")
        if n.isdigit():
            list1.append(int(n))
        elif n=="/":
            break
        else:
            print("invalid input, re-enter")
    return list1


def aornlist(): 
    while True: 
        typeoflist=input("what type of list do you what? enter \"a\" for a alphabet list, \"n\" for a number list")
        if typeoflist == "a":   
            return getalist()   
            break
        elif typeoflist == "n": 
            return getnlist()   
            break
        else:   
            print("invalid input:")


def insertion_sort():

    list1=aornlist()
    print(list1)
    list2=[]
    print(list2)

    LOOP=len(list1)
    min=list1[0]

    for i in range(LOOP):
        min = list1[0]
        for j in list1:
            print("j:", j)
            print("min:", min)
            if j < min:
                min = j
                print("j is less than min")

        list2.append(min)
        list1.remove(min)
        print("list1 :", list1)
        print("list2 :", list2)       
    return list2


#print(insertion_sort())


def bubble_sort():
    
    list1=aornlist()
    print(list1)
    sorted_flag = False
    list2 = []

    while not sorted_flag:
        list2 = list1.copy()

        for i in range(len(list1) - 1):
            n1 = list1[i]
            n2 = list1[i + 1]

            if n1 > n2:
                list1[i] = n2
                list1[i + 1] = n1
                print(list1)

        if list1 == list2:
            sorted_flag = True

    return list1


print(bubble_sort())



