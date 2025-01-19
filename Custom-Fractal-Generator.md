In the Fractal presets, there is a preset called "2d_custom_fractal". If you use this, then you will be able to input any equation, and it will use it to build your fractal! I created a whole new math language just for this, though it works pretty much the same as normal math.

Video explanation: https://youtu.be/7a5r8Jo8osc

Allowed variables: x, y, zx, zy, prevZx, prevZy, pi, phi, zeta3, gamma, catalan

Allowed Operators: +, -, *, /, ^, % (% is for modulous)

Allowed Functions: sin, sinh, asin, cos, cosh, acos, tan, tanh, atan, sqrt, log, exp, abs, ceil, floor, rand, round, toDegrees, toRadians

------------------------------------------------------------------------------------------------------------------

To change the equation, use the command /FractalWorldSet customFractalEquation. 

You will need to use 3 arguements: zxFormula, zyFormula, and EscapeRadius. Each of these must be surrounded by quotation marks like these: " "

The standard escape radius for most fractals is 4, but this can also be an equation if you want. Keep in mind this might lead to weird results.

--------------------------------------------------------------------------------------------------------------------

Here are a few examples:

Mandelbrot: "zx * zx - zy * zy + x" "2 * zx * zy + y" "4"

Burning Ship: "abs(zx) * abs(zx) - abs(zy) * abs(zy) + x" "2 * abs(zx) * abs(zy) + y" "4"

Cactus: "(zx^3 - 3 * zx * zy^2) + ((x - 1) * zx - y * zy) - x" "(3 * zx^2 * zy - zy^3) + ((x - 1) * zy + y * zx) - y" "4"

Just a really crazy one: "((zx^3 - 3 * zx * zy^2) / (1 + zx * zx + zy * zy)) + x" "((3 * zx^2 * zy - zy^3) / (1 + zx * zx + zy * zy)) + y" "4000"

Something using trig to prove it works: "zx * zx - zy * zy + y + (zx * zx - zy * zy + y) / (sin(x + 2) * 101.01001)" "2.2 * zx * zy + cos(y) - 0.4" "4"

-----------------------------------------------------------------------------------------------------------------------

Have fun editing the equations randomly, or putting in your own types of formulas. I might make this work with Z and C eventually, but those were giving me some problems. I also plan on making a competition or something on release and making a video with a ton of cool custom fractal presets that people make. If you want to submit a custom fractal preset, there should be a channel in my Discord server for it.

Here is 58 more examples all from this video below. The numbers and order match the video. Thank you Qwertious and Essence_of_Toast for helping!

https://www.youtube.com/watch?v=i54qZL8hEhU

1. Rift "zx^2-zy^2+x" "zy^2-zx^2-y" "4"

2. Longbrot "zx^2 - zy^2 + x + sin(x)" "2 * zx * zy + y * cos(y)" "4"

3. Toast "abs(zx)^2 - abs(zy)^2 + x^2" "2 * abs(zx) * abs(zy) + y^3" "1 * exp(x)"

4. Axium "tan(zy * zx) + x - prevZx" "zy^2 * zx + y" "4"

5. Stingray Bomber "((zx^3 - 3 * zx * zy^2) / (1 + zx * zx + zy * zy)) + x" "((3 * zx^2 * zy - zy^3) / (1 + abs(zx * zx + zy) * zy)) + y" "4000"

6. 1st Degree Burned Ship "sin(zx) * round(zx) - sin(zy) * abs(zy) + x" "2 * cos(zx) * abs(zy) + y" "40"

7. Fabric Grid "4 * zx * (1 - zx) + x" "4 * zy * (1 - zy) + y" "4"

8. :ScaredLittleOrangeMan: "zx^3 - tan(zy^2) + x * 2" "4 + x * zx * zy + y" "4"

9. ScaredLittleOrangManItalics "zx^3 - tan(zy^2) + x * 2" "4 + x * zx * zy + y + x" "4"

10. ScaredLittleSpiderMan "zx^5 - tan(zy^4) + x * 2" "4 + x * zx * zy + y" "4"

11. oh no "zx^5 - tan(zy^4) + x * 2" "4 + x * zx * zy + y" "40"

12. Q - Tree "2^zx * sin(zy)+x" "2^zx * cos(zy)+y" "1000"

13. Cosmic Oven "sin(zx) * abs(zx) - sin(zy) * abs(zy) + x" "2 * cos(zx) * abs(zy) + y" "4000"

14. Yoda "sin(zx) * sin(zx) - sin(zy) * sin(zy) + x" "2 * sin(zx) * sin(zy) + y" "4"

15. Hershey Kiss "2^(zx)+x" "sin(zy)+y" "4"

16. The Eye of Fracton "zx + prevZx - zy - prevZy + x" "zx - prevZx + zy - prevZy + y" "4"

17. Hammerhead Spaceship "((zx^3 - 3 * zx * zy^2) / (1 + zx * zx + zy * zy)) + x" "((3 * zx^2 * floor(zy - zy^3)) / (1 + log(zx * zx) + zy * zy)) + y" "4"

18. F I S H "(zx-zy)^2+sin(x)" "2^(zx-zy)+cos(y)" "4"

19. Sauropod "zx^2 - zy^2 + x" "2 * zx * abs(zy) + y" "4"

20. Cave "(zx^2 - zy^2 + x) * cos(x) + sin(y)" "2 * zx * zy * cos(y) + sin(x)" "4"

21. Bullet "zx * 2^(zy) + x" "zy * 2^(zx) + y" "4"

22. Target "((zx^3 - 3 * zx * zy^2) / (1 + zx * zx + zx * zx)) + x" "((3 * zx^2 * zy - zy^3) / (1 + zx * zy + zy * zy)) + y" "4000"

23. Angelic Box "((zx^3 - 3 * zx * zy^2) / (1 + zx * zx + zy * zy)) + x" "((3 * zx^2 * zy - zy^3) / (1 + log(zx * zx) + zy * zy)) + y" "4"

24. Shatterwave "tan(zx)-floor(zy)^5+x" "zx!-cos(zx)+y" "4"

25. Cool Floating Point Error "exp(zx + ceil(zy + y) + x)" "zx + (zy * y)" "4"

26. Mandelbrot but it was Dragged across the floor "zx * zx - zy * zy + 1.5^x" "y + 1.5 * zx * zy" "4"

27. Power 2 Mandelbrot "zx^3 - 3 * zx * zy^2 + x" "3 * zx^2 * zy - zy^3 + y" "4"

28. Power 3 Mandelbrot "zx^4 - 6 * zx^2 * zy^2 + zy^4 + x" "4 * zx^3 * zy - 4 * zx * zy^3 + y" "16"

29. idk lol "(zx + y) * sin(x) + (zx^3)" "zx + cos(y * zy + zx) * (zx + zy)" "4"

30. Pan "(zx^2 - 3 * zx * zy^3) + ((x + 1) * abs(zx - y * zy) - x)" "abs((3 * zx^2 * zy - zy^3)) + ((x - 1) * abs(zy + y * zx) - y)" "5"

31. "Watermelon" "sin(zx) * toRadians(zx) - sin(zy) * abs(zy) + x" "2 * cos(zx) * tan(zy) + y" "40"

32. Neuron "((zx^3 - 3 * zx * zy^2) / (1 + zx * zx + zy * zy)) + x" "((3 * zx^2 * floor(zy - abs(zy^3))) / (1 + ceil(zx * exp(zx)) + zy * zy)) + y * x" "4"

33. Sunken Ship "zx * zx - zy * abs(zy + x)" "2 * zx * zy * sqrt(abs(x)) + y" "4"

34. Kamehameha "asin(zx) * abs(zx) - sinh(zy) * abs(zy) % x" "2 * acos(zx) + tanh(zy) + y" "40"

35. Instability "cos(zx) * ceil(zx) - sin(zy) * abs(zy) + x" "2 * cos(zx) * tan(zy) + y" "400"

36. Spikey Ship "zx^2-zy^2-(2 * zx * zy+y)+x" "2 * zx^2 * zy+(zx^2-zy^2+x) * zy+y" "4"

37. Boat "zx + (zy * x) + y" "tan(zx * zy) + y" "4"

38. The Other Boat "zx + (zy * x) + x" "tan(zx + exp(y) * zy) + y" "4"

39. Nose + Mustache "(zx^2 - zy^2) * cos(zy) + x" "2 * zx * zy * sin(zx) + y" "4"

40. B E A N (somehow lost the formula)

41. Barcode "4 * zx * (1 + round(zx)) + x" "4 * zy * (1 - zy) + y" "4"

42. Plasma "2^((zx+zy)^2)+x" "sin((zx-zy)^2)+y" "4"

43. Stereo "sin(zx) - cos(zy) + x" "cos(zx) + sin(zy) + y" "4"

44. Fat Spaceship "cos(zy * zx) + x - prevZx" "abs(zy^2) * prevZy * x + y" "4"
 
45. Music Note "(zx^3 - 3 * zx * zy^2) + ((x - 1) * abs(zx - y * zy) - x)" "abs((3 * zx^2 * zy - zy^3)) + ((x - 1) * zy + y * zx) - y" "4"

46. Morph Note "(zx^3 - 3 * zx * zy^2) + ((x - 1) * abs(zx - y * zy) - x)" "abs((3 * zx^2 * zy - zy^3)) + ((x - 1) * abs(zy + y * zx) - y)" "5"

47. Phoenix "zx^2 - zy^2 + x + prevZx * 0.5" "2 * zx * zy + y + prevZy * 0.5" "4"

48. Spear of Justice "((zx^3 - 3 * zx * zy^3) / (1 + zx * zx + zy * zy)) + x" "((3 * zx^2 * zy - zy^3) / (1 + abs(zx * zx + zy) * zy)) + y" "4000"

49. Hurricane "zx^5 - zy^5 + x" "-0.000001 * zx^4 * zy + y" "4"

50. "Finally something without a circular border" "((abs(zx^3 - 3 * zx * zy^2)) / (1 + zx * zx + zy * zy)) + x^1.5 * y / 2" "((2.5 * abs(zx^2 * zy - floor(zy^3))) / (1 + abs(zx * sin(zx) + round(zy)) * zy)) + y" "4"

51. "Finally something without a circular border" EX "((abs(zx^3 - 3 * zx * zy^2)) / (1 + zx * zx + zy * zy)) + x^1.5 * y / 2" "((2.5 * abs(zx^2 * zy - floor(zy^3))) / (1 + abs(zx * sin(zx) + round(zy)) * zy)) + y" "4000"

52. Roche Planet "zx^2 - cos(zy * round(zy)) + rand(x)" "2 * asin(zx * zy) + y" "4"

53. Umbrella "ceil(zx) * zx-floor(zy) * zy+x" "floor(zx) * ceil(zy)+zx * zy+y" "4"

54. Waves "zx^2-zy^2+sin(x^2)+tan(exp(y))" "ceil(zx)-floor(zy)-tan(y^2)-sin(exp(x))" "4"

55. Blobular Propulsion "2^(sin(zx+zy)+1)+x" "sin(2^(zx-zy)^2)+y" "4"

56. Not a FISH "exp(zx)-zy^3+tan(x)+cos(x)+y" "ceil(zx)-floor(zy)+sin(y)+x" "4"

57. "Modern Art" "zx^2-zy^3+x" "ceil(zx)-floor(zy)+y" "4"

58. "Modern Art 2: Electric Boogaloo" "zx^2-zy^3+x" "ceil(zx)-floor(zy)+sin(y)" "4"


