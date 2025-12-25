# QuizApplication
q1='''Is python case sensitive when dealing with identifiers?
a.Yes
b.No
c.Machine Independent
d.None'''

q2='''Which of the following is not a keyword
a.eval
b.assert
c.local
d.pass'''

q3='''Which one of these is floor division operator?
a./
b.//
c.%
d.None'''

q4='''What is the output of this 3*1**3?
a.27
b.9
c.3
d.1'''

questions={q1:"a",q2:"a",q3:"b",q4:"c"}

print("Hello ",input("Enter your Name:")," Welcome to quiz")
score=0

for (k,v) in questions.items():
  print(k)
  option=input("Do you want to skip this question (yes/no):")
  if option=="yes":
    continue
  ans=input("Enter your answer(a/b/c/d):")
  if v==ans:
    score+=1
    print("Congratulations you got 1 point")  
  else:
    print("You lost 1 point")
  print("Current score is:",score)

print("Final Score:",score)



#https://replit.com/@janakiramyalla0/QuizApplication
