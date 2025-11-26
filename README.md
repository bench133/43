# 43
code15
f = open('26.txt')
n = int(f.readline())
x0 = 1633046400
y0 = x0 + 31*24*60*60
pr = [0]*(y0-x0+1)
for i in range(n):
    a, b = map(int, f.readline().split())
    a = max(a, x0)
    if b == 0:
        pr[a-x0] += 1
    else:
        pr[a-x0] += 1
        pr[b-x0] -= 1
for i in range(1, len(pr)):
    pr[i] += pr[i-1]
x1 = 1633305600
y1 = x1 + 7*24*60*60
mx = t = 0
for i in range(x1-x0, y1-x0):
    if pr[i] > mx:
        mx = pr[i]
        t = 0
    if pr[i] == mx:
        t += 1
print(mx, t)
