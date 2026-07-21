students=[]
while True:
    print("\n-----StudentRecordSystem-----")
    print("1.AddStudent")
    print("2.ViewStudent")
    print("3.SearchStudent")
    print("4.UpdateMarks")
    print("5.DeleteStudent")
    print("6.SortByMarks")
    print("7.MarksGreaterThan75")
    print("8.ExportTop3")
    print("9.Backup")
    print("10.Count")
    print("11.Exit")
    ch=int(input("EnterYourChoice:"))
    if ch==1:
        name=input("EnterName:")
        roll=int(input("EnterRollNo:"))
        marks=int(input("EnterMarks:"))
        students.append([name,roll,marks])
        f=open("student.txt","a")
        f.write(name+","+str(roll)+","+str(marks)+"\n")
        f.close()
        print("StudentAddedSuccessfully")
    elif ch==2:
        for i in students:
            print(i)
    elif ch==3:
        roll=int(input("EnterRollNo:"))
        for i in students:
            if i[1]==roll:
                print(i)
    elif ch==4:
        roll=int(input("EnterRollNo:"))
        for i in students:
            if i[1]==roll:
                marks=int(input("EnterNewMarks:"))
                i[2]=marks
                print("MarksUpdated")
    elif ch==5:
        roll=int(input("EnterRollNo:"))
        for i in students:
            if i[1]==roll:
                students.remove(i)
                print("RecordDeleted")
                break
    elif ch==6:
        students.sort(key=lambda x:x[2],reverse=True)
        print("StudentsSortedByMarks")
        for i in students:
            print(i)
    elif ch==7:
        print("StudentsWithMarksGreaterThan75")
        for i in students:
            if i[2]>75:
                print(i)
    elif ch==8:
        students.sort(key=lambda x:x[2],reverse=True)
        f=open("top3.txt","w")
        for i in students[:3]:
            f.write(str(i)+"\n")
        f.close()
        print("Top3Exported")
    elif ch==9:
        f=open("backup.txt","w")
        for i in students:
            f.write(str(i)+"\n")
        f.close()
        print("BackupCreated")
    elif ch==10:
        above=0
        below=0
        for i in students:
            if i[2]>90:
                above=above+1
            if i[2]<35:
                below=below+1
        print("StudentsAbove90=",above)
        print("StudentsBelow35=",below)
    elif ch==11:
        print("ThankYou")
        break
    else:
        print("InvalidChoice")
