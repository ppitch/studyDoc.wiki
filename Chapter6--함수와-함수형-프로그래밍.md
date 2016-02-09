## 함수
함수 설정시 변수 선언 후 함수 정의시 변수를 함수 매개변수값에 선언을 한 후 호출을 하게 되면 최초 선언한 변수값으로 계속
리턴한다. 단, 함수의 매개변수값을 넣을경우 새로 넣은 인자값으로 지정된다.

    a = 10
    def foo(x=a):
        return x
    a = 5
    print foo()  #---> 10으로 출력됨
    print foo(5) #--->  5로 출력됨

    --------------- 함수를 통한 배열 할당 ---------------
    def foos(x, items=[]):
        items.append(x)
        return items

    foos(1)
    foos(2)
    foos(3)

    for i in foos(4):
        print i #--> 1,2,3,4 가 출력됨


## 매개변수
함수의 매개변수를 지정할때 별표(\*)를 지정하면 여러개의 매개변수를 저장할 수 있다. 별표(\*)가 한개이면 이전까지 개별로 설정한 
매개변수 갯수 이후의 위치에서 키워드를 설정하지 않은 매개변수까지 저장한다. 별표(\*)가 두개이면 키워드를 설정한 매개변수 값만 저장한다. 중요한 점은 **은 맨 마지막에 지정해야 한다는 점이다.

    def Test(a, *args, **params):
        print "a=",a            #----> 1 출력
        print "args=",args      #----> (2,a,2,3,4) 출력
        print "params",params   #----> {x:1, y:2, z=3} 출력

    Test(1, 2, "a", 2, 3, 4, x=1, y=2, z=3)
    
## 매개변수 전달
입력으로 넘어오는 값을 변경할 경우 문제를 발생시킬 위험이 있으므로 아래와 같은 코딩은 피하는것이 좋다.

    a = [1,2,3,4,5]
    def square(items):
        for i, x in enumerate(items):
            items[i] = x * x

    square(a)
    print a #---> [1, 4, 9, 16, 25]로 출력 및 a 변수값 변경이 됨

## 유효 범위
함수내에서 지역변수가 아닌 전역변수를 선언하여 사용할 경우 global을 선언해서 사용한다.

    a = 1
    b = 100
    def foo():
        global a #---> 전역변수 선언
        a = 10
        b = 999

    foo()
    print a #---> 10으로 변경되어 출력
    print b #---> 100으로 출력

파이썬에서는 함수내 함수를 선언할 수 있는 중첩 함수를 허용한다.
  
    def countdown(start):
        n = [] #---> 파이썬 2에서는 중첩함수내에 동일한 변수명이 있을 경우 동작 X 대신 리스트 또는 사전에 넣고 실행 가능.
        n.append(start)
        def display():
            print('T-minus %d' % n[0])
        def decrement():
            #nonlocal n ---> 파이썬 3에서는 nonlocal을 사용하여 상위 함수의 변수를 동일하게 사용하도록 선언 가능하다.
            n[0] -= 1
        while n[0] > 0: #---> while문으로 내부 함수인 display, decrement 함수 반복 호출
            display()
            decrement()

    countdown(12)

## 객체와 클로저 함수 
함수는 함수를 통해 호출을 할 수 있다.

    def callfunc(func):
        return func() #---> 매개변수로 받은 함수명으로 함수를 실행한다.

    def helloWorld():
        return 'Hello World'

    result = callfunc(helloWorld) #---> callfunc을 통해 helloWorld 함수를 호출
    print result #---> Hello Wolrd 출력

아래와 같이 게으른 평가 또는 지연평가라는 개념에 기초하여 함수를 수행할 수 있다.

    from urllib import urlopen
    def page(url):
        def get():
            return urlopen(url).read()
        return get #--> get 함수 정보 리턴

    python = page("http://www.python.org") 
    pydata = python() #--> get 함수의 객체 주소값을 리턴 받는다 
    print pydata #--> get함수를 실행하여 출력한다.

## 장식자
객체의 작동방식을 변경하거나 향상시키는 일을 투명하게 수행할 수 있다. 장식자는 특수문자 @로 정의하여 사용한다.
내가 받아들인 쓰임새로는 Spring의 AOP같은 느낌?

    def verbose(func):
        print "Begin", func.__name__
        func() # ---> 매개변수로 받은 함수를 실행한다.
        print "End", func.__name__

    @verbose #--> 위의 verbose 함수를 지정한다. ex) verbose(square()) 형태로 호출
    def square():
        print "hello, world"

장식자는 아래와 같이 인수 형태로 받을 수 있다.

    event_handlers = {} #---> 함수 이벤트 헨들러 정보를 담을 변수
    def eventhandlers(event):
        def register_function(f):
            event_handlers[event] = f #---> 매개변수 명으로 위의 event_handler 변수에 정보를 담는다.
            return f
        return register_function

    @eventhandlers('BUTTON')
    def handle_button(msg):
        print "handle_button"
    
    buttonEvents = event_handlers['BUTTON'] #---> handle_button 함수 정보 변수에 할당
    buttonEvents() #---> handle_button 출력

## yield
yield 키워드를 사용하는 방식은 크게 생성기로 불리는 객체를 정의하거나 코루틴 함수를 정의하여 사용할 수 있다.

    ----------- 객체 정의를 통한 yield 키워드 사용 ----------
    def countdown(n):
        print "Counting down from %d" % n
        while n > 0:
            yield n #---> yield 변수 정의 형태로 표현
            n -= 1
        return

    c = countdown(10)
    print c.next() #---> Counting down from 10 과 10출력
    print c.next() #---> 8 출력

    ----------- 코루틴 함수 정의를 통한 yield 키워드 사용 ----------
    def receiver():
        print "Ready to receive"
        while True:
            n = yield #---> yield문을 대입 연산자 형태로 표현
            print "Got %s" % n
        
    r = receiver()
    r.next() #---> yield까지만 실행하고 멈춘다.
    r.send(1) #---> Got 1 출력
    r.send(2) #---> Got 2 출력

## 리스트 내포와 생성기 표현식
리스트 내포는 아래와 같이 리스트내에 for문 및 조건절을 통해 배열을 재정의 할 수 있다.
   
    a = [-3, 5, 2,-10, 7, 8]
    b = 'abc'
    c = [2*s for s in a] #--> a배열 값들에 2를 곱한 결과가 저장
    d = [s for s in a if s >= 0] #--> a배열 값들 중 0이상인 값들만 저장
    e = [(x,y) for x in a #--> (5,'a'), (5,'b'), (5, 'c'), (2, 'a'), (2, 'b'), (2, 'c').. 형태로 저장
               for y in b
               if x > 0]

아래와 같이 생성기 표현식은 괄호안에서 바로 반복을 통해 즉시 처리되지 않으며, next()함수 호출마다 순서대로 처리된다.

    a = [1, 2, 3, 4]
    b = (10*i for i in a)
    print b.next() #---> 10 출력

## 재귀
재귀 호출시 python은 다른 언어와 달리 최적화를 수행하지 않으며, 최대 재귀 깊은 1000으로 지정되어 있다.
1000이상 초과시 강제 종료 된다.

    def flatten(lists):
    for s in lists:
        if isinstance(s, list):
            flatten(s) #---> 동일 함수 재귀 호출
        else:
            print s
            
    items = [[1,2,3],[4,5,[5,6]],[7,8,9]]
    flatten(items) #---> 1,2,3,4,5,6,7,8,9가 출력된다

## eval, exec, compile 함수
1. eval 함수
eval 함수는 표현식을 담은 문자열을 실행하고 실행한 결과를 리턴한다.

    import math
    x = 0
    a = eval('3*math.sin(3.5+x) + 7.2') #--> 표현식의 결과를 리턴
    print a #--> 6.14765031693 출력

2. exec 함수
eval 함수와 비슷하게 표현식이 담긴 문자열을 실행하고 결과를 리턴한다.

    a = [3, 5, 10, 13]
    exec "for i in a: print(i)" #---> 3, 5, 6, 10을 출력한다.

3. compile 함수
exec 함수 또는 eval함수 안에 문자열을 직접 담으면 매번 호출시 바이트코드로 컴파일 후 실행하므로 미리 compile 함수를 통해
compile 후 실행한다.

    s = "for i in range(0, 10): print i"
    c = compile(s, '', 'exec') #--> 세번째 인자는 필수로 exec, eval, single 세개중에 하나를 지정한다.
    exec(c) #--> 0~9까지 출력
    eval(c) #--> 0~9까지 출력

