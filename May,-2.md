Feature points:Key points
SIFT,SURF->恆久(SIFT,Scale-In variant Feature Transform)
找keypoint時,捨去重複的點,利用其他的點來matching
SIFT:與縮小的圖片相減(高斯)，檢查是相同的點是否還在
template matching 取一個KERNEL再相整張找片進行比對
FAST,Harris->角點
縮小:解析度改變

抗旋轉、放大、縮小
放大1.3倍 刻度變1/1.3
w hat

feature mapping/matching
warping/interploation
feautres

CNN

比較四個找keypoints抗旋轉的方法