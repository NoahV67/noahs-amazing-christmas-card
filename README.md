
import os
import random
import turtle
import winsound

name = input("Who is the card for? ")

screen = turtle.Screen()
screen.setup(600, 700)
screen.bgcolor("midnight blue")
screen.title("My Christmas Card")

pen = turtle.Turtle()
pen.hideturtle()
pen.speed(0)
pen.penup()

def draw_triangle(x, y, width, height, colour):
    pen.goto(x - width / 2, y)
    pen.color(colour)
    pen.begin_fill()
    pen.goto(x + width / 2, y)
    pen.goto(x, y + height)
    pen.goto(x - width / 2, y)
    pen.end_fill()

draw_triangle(0, -140, 220, 110, "forest green")
draw_triangle(0, -70, 170, 110, "forest green")
draw_triangle(0, 0, 120, 110, "forest green")

pen.goto(-20, -200)
pen.color("saddle brown")
pen.begin_fill()

for side in range(2):
    pen.forward(40)
    pen.left(90)
    pen.forward(60)
    pen.left(90)

pen.end_fill()

pen.goto(0, 120)
pen.dot(30, "gold")

pen.goto(0, -300)
pen.color("white")
pen.write(
    "Merry Christmas, " + name + "!",
    align="center",
    font=("Arial", 26, "bold")
)

screen.tracer(0)

snow_pen = turtle.Turtle()
snow_pen.hideturtle()
snow_pen.penup()
snow_pen.color("white")

snowflakes = []

for i in range(60):
    x = random.randint(-300, 300)
    y = random.randint(-350, 350)
    speed = random.randint(1, 4)
    snowflakes.append([x, y, speed])

def animate():
    snow_pen.clear()

    for flake in snowflakes:
        snow_pen.goto(flake[0], flake[1])
        snow_pen.dot(flake[2] + 2)

        flake[1] = flake[1] - flake[2]

        if flake[1] < -350:
            flake[1] = 350

    screen.update()
    screen.ontimer(animate, 40)

animate()

light_pen = turtle.Turtle()
light_pen.hideturtle()
light_pen.penup()

colours = ["blue", "green", "orange", "cyan", "hot pink", "white"]

light_spots = [
    (-60, -110),
    (50, -90),
    (-30, -40),
    (35, -10),
    (0, 40),
    (-10, 75)
]

def twinkle():
    light_pen.clear()

    for spot in light_spots:
        light_pen.goto(spot[0], spot[1])
        light_pen.dot(14, random.choice(colours))

    screen.update()
    screen.ontimer(twinkle, 400)

twinkle()

folder = os.path.dirname(os.path.abspath(__file__))
tune = os.path.join(folder, "christmas_tune.wav")

winsound.PlaySound(
    tune,
    winsound.SND_FILENAME | winsound.SND_ASYNC
)

turtle.done()






