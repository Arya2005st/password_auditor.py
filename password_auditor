import itertools
from datetime import datetime
import hashlib
import requests
class PasswordAuditor:
    def __init__(self, paswords ):
        self.pas= paswords
        self.common = {'123456' , 'password' , 'S@ara!653**'}
    def score(self , password):
       points = 0
       character = '@' , '#' ,'!', '*'
       if len(password) >= 8:
         points += 1
       if any(i.isupper() for i in password):
         points += 1
       if any(i.isdigit() for i in password):
         points += 1 
       if any(i in character for i in password):
         points += 1
       return points 
    def score_all(self):
       result = list(map(self.score , self.pas ))
       return result
    def weak_password(self):
        res =list(filter(lambda x: self.score(x) < 3 , self.pas)) 
        return res
    def score_dict(self):
       combination = zip(self.pas , self.score_all())
       #print(sorted(combination,  key= lambda x : x[1]))
       return dict(sorted(combination , key= lambda x : x[1]))
    def common_check(self):
       answers = list(map(lambda x : x in self.common , self.pas))
       return dict (zip(self.pas , answers))
    def brute_force(self , target):
      alphabet = 'abcd'
      attempts = 0
      guess = ''
      start = datetime.now()
      for n in range(1 , 6):
          for c in itertools.product(alphabet , repeat= n):
             attempts += 1
             result1 = guess.join(c)
             if result1 == target:
               end = datetime.now()
               print('Guess Is Comeletely Correct' , attempts)
               print(end - start )
               return result1 , attempts
      end = datetime.now()
      print(end - start )
      return None, attempts
    def powned_check(self, password):
      hashed = password.encode()
      res = hashlib.sha1(hashed)
      res2 = res.hexdigest().upper()
      prefix = res2[:5]
      suffix = res2[5:]
      url = 'https://api.pwnedpasswords.com/range/' + prefix   
      response = requests.get(url) 
      for s in response.text.splitlines():
         parts = s.split(':')
         if parts[0] == suffix:
            return int(parts[1])
      return 0
    def report(self):
       print(datetime.now().strftime('%Y-%m-%d , %H:%M:%S'))
       for sel in self.pas:
            point = self.score(sel)
            com =  sel in self.common
            pown = self.powned_check(sel)
            if point < 3 :
                status ='weak'
            else:
                status = 'strong'
       print(f'{sel} | {point} | {status} | {com} | {pown}')
pa = PasswordAuditor(['ar328Y!A' ,'s4815@@ra#!hd386'])
print(pa.score_all())
print(pa.score('s4815@@ra#!hd386'))
print(pa.score('ar328Y!A')) 
print(pa.weak_password())
print(pa.score_dict())
print(pa.common_check())
print(pa.brute_force('igiut'))
print(pa.powned_check('65ka**rine@96865!#'))
print(pa.powned_check('password'))
print(pa.report())
