## 조건부 정의
함수를 조건에 조건에 따라 두가지 이상의 버전을 정의하여 사용할 수 있다.

    debug = True
    x = 2.2

    if debug:
        def test(x):
            if not isinstance(x, float):
                raise TypeError("Excepted a float")
            return x * x
    else:
        def test(x):
            return x * x
    
    result = test(x)
    print result

## 루프와 반복
    --- For 문 ---
    1. 일반 For문
    aList = [1,2,3,4,5]
    for list in aList:
        print list
    
    2. 반복 변수 처리
    everyList = [["apple","pine","orange"], (3,4,5)] ---> 2차원 이상 배열 또는 튜플도 반복 변수 처리 가능
    for x,y,z in everyList:
        print x
        print y
        print z
   
    3. Zip 함수
    a = [1,2,3,4,5]
    b = [1,2,3,4]
    for x,y in zip(a,b) : #---> 변수의 길이 중 최소 길이의 값으로 반복문이 실행된다.
        print x #a의 항목을 순서대로 출력
        print y #b의 항목을 순서대로 출력

    --- While 문 ---
    i = 1
    while i <= 10:
        print "Test While"+str(i)
        i += 1 ---> * 파이썬에는 i++ 또는 i--의 증감 및 감산 연산자가 없다.

## 예외 처리
    --- 에러별 예외 처리 예제 ---
    try:
        # IOError #
        f = open("foo")
    
        # TypeError #
        a = "aaa"
        b = 1
        c = a + b 
    
        # Name Error
        name = "Test Name Error"
        print names
    except IOError as e:
        print "IO Error"
    except TypeError as e:
        print "Type Error"
    except NameError as e:
        print "Name Error"
    finally:
        f.close() # 결과 상관없이 실행

    --- 에러 재정의 ---
    class CreateError(IOError):
        print "New Error Create Method"
    
    def error1():
        raise CreateError("IO Error")

    try:
        error1()
    except IOError as e:
        if type(e) is CreateError:
            print "Create Error"

## with 문
    ------------------------------- 일반적인 파일 write 예 ------------------------------------
    try:
        f = open("./foo.txt", "a")
        f.write("Debugging\n")
        f.write("Done\n")
    
    except IOError as e :
        print "IOError"
    finally:
        f.close()
        
    ---------------------------------with문 파일 write 예 ------------------------------------
    try:
        with open("./foo.txt", "a") as f: #---> with문은 finally문의 close 역할까지 포함되어 있다.
            f.write("Debugging\n")
            f.write("Done\n")
    
        import threading
        lock = threading.Lock()
        with lock:
            print "Lock"
    except IOError as e :
        print "IOError"