# 94.Currency-note-counter

def no_notes(a):
    Q = [500, 200, 100, 50, 20, 10]  # denominations
    x = 0

    for q in Q:
        x += a // q             
        a = a % q              

    if a > 0:
        x = -1

    return x

print(no_notes(500))
print(no_notes(560))
OUTPUT:
1
3
