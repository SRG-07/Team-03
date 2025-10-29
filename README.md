# Team-03
Instant Drag

Task 02:
1) I imported libraries like pytorch, hugging face, and utility tools for training and visulization
2) Then i loaded the low_res(LR) and high_res(HR) image pairs. Later i resized LR images to 64*64 and HR to 128*128.
3) Then i imported the EDSR(2x scaling) from hugging face. Used MSE loss and Adam optimizer to minimse pixel difference between supper resolution and HR image
4) At last using matplotlib i plotted the graph for training and validation loss
