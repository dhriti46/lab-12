# lab-12
a. 
import numpy as np
import matplotlib.pyplot as plt
fs = 1000
t = np. linspace(0,1,fs, endpoint=False)
sinel1 = np.sin(2 * np.pi * 5 * t)
sine2 = np.sin(2 * np.pi * 10 * t)
sum_signal = sinel + sine2

plt.figure(figsize=(10,4))
plt.plot(t,sum_signal,label="5Hz + 10Hz")
plt.title("Sum of 5 Hz and 10 Hz Sine Waves") 
plt.xlabel ("Time [s]")
plt.ylabel ("Amplitude")
plt.legend()
plt.grid()
plt.show()

b. 
import numpy as np 
import matplotlib.pyplot as plt
fs = 500
T = 2
t = np. linspace(0, T, int(fs*), endpoint=False)

Sine = np.sin(2 * np.pi * 5 * t)
cosine = np.cos(2 * np.pi * 10 * t)
product_signal = sine * cosine

plt.figure figsize=(10, 4)) 
plt.plott, product_ signal,label="5Hz Sine x 10Hz Cosine")
plt.title("b. Multiplication of 5 Hz Sine and 10 Hz Cosine") 
plt.xlabel("Time [s]")
plt.ylabel ("Amplitude")
plt.legend() 
plt.grid()
plt.show()

c.
import numpy as np
import matplotlib.pyplot plt 
fs = 1000
t = np. linspace (0,1,fs, endpoint-False)
original = np.sin(2 * np.pi * 5 * t)
shifted = np.sin(2 * np.pi * 5 * (t - 0.1))
plt.figure(figsize=(10,4) )
plt.plot(t,original,label="Original 5Hz Sine")
plt.plott(t,shifted, label="Shifted by 0.1s", linestyle="--")
plt.title("c.Time Shifted of 5 Hz Sine")
plt. xlabel ("Time (s]")
plt. y label ( "Amplitude")
plt. legend() plt-grid)
plt. show()

d.
import numpy as np
import matplotlib.pyplot as plt
fs = 1000
t = np. Linspace(0,1,fs, endpoint=False)
original = np.sin(2 * np.pi * 10 * t)
scaled = 3 * oniginal

plt. figure(figsize=(10,4))
plt. plot(t,original,label="Original 10Hz Sine")
plt. plot(t,scaled, label="Scaled x3", linestyle="__"）
plt. title( "Amplitude Scaling of 10 Hz Sine") plt.xlabel("Time [s/")
plt. ylabel ("Amplitude")
plt. legend()
plt.grid()
plt. show()

e.
import numpy as np 
import matplotlib.pyplot as plt 
fs = 1000
t = np. Linspace(0,1,fs, endpoint=False)
original = np.sin(2 *np.pi * 5 * t)
reversed_signal = np.sin(2 * np.pi * 5 * (-t))
plt. figure figsize=(10,4))
plt.plot(t, original, label="Original 5Hz Sine")
plt.plot(t, reversed_signal, label="Reversed in Time", linestyle="--") 
plt. title("Time Reversal of 5 Hz Sine") 
plt.xlabel("Time (s]")
plt. ylabel ("Amplitude")
plt. legend()
plt.grid()
plt. show()
