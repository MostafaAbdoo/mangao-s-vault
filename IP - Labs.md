#### Lab 2
```octave
I = imread('Jaguar.bmp');
figure, imhist(I(:,:,1)), title('Red Histogram'); % hist for histogram, and 2 for green and 3 for blue
figure, imshow(I), title('Orig Img'); % to show image
R = imresize(I, [NewHeight NewWidth]); % if u want to do an operation on two images they have to be in the same size
% u can sub normal but when u add: NewVal = Img1 × fraction + Img2 × (1 – fraction)
GrayImg = rgb2gray(Img);
BrightImg = uint8(Img + Val);

% functions: make the file name same name as the function and save it as .m extension
```
```octave
function [ result ] = GetImageChannel(image, channelName)
    result = image;
    [H W L] = size(image);
    if (L == 1)
        return;
    end
    zeroMatrix = zeros(H, W);
    if (strcmp(channelName, 'Red'))
        result(:,:,2) = zeroMatrix;
        result(:,:,3) = zeroMatrix;
    elseif (strcmp(channelName, 'Green'))
        result(:,:,1) = zeroMatrix;
        result(:,:,3) = zeroMatrix;
    elseif (strcmp(channelName, 'Blue'))
        result(:,:,1) = zeroMatrix;
        result(:,:,2) = zeroMatrix;
    end
end
```
```octave
function [ result ] = Translate(image, Xoffset)
[H W L] = size(image);
result = uint8(zeros(H, W, L));
for y=1:H
    for x=1:W
        newX = x + Xoffset;
        if (newX > W || newX < 1)
            continue;
        end
        result(y, newX, :) = image(y, x, :);
    end
end
end
```
#### Lab 3
```octave
%% Smoothing
avg_filter9 = ones(9,9)./81;
% or
gaus_filter = [1 2 1; 2 4 2; 1 2 1]./16;
avg_img9 = imfilter(i, avg_filter9);
figure, imshowpair(i, avg_img9, 'montage');

med_img = medfilt2(i2, [5 5]); % for black and white noise
minfilter_img = ordfilt2(i_salt, 1, ones(3,3)); % for white noise
maxfilter_img = ordfilt2(i_salt, 9, ones(3,3)); % for black noise. (9 is MAX based on ur array size)
lap5 = [0 -1 0; -1 5 -1; 0 -1 0]; % sharpening
lap9 = [-1 -1 -1; -1 9 -1; -1 -1 -1]; % point sharpening
ec = edge(i, 'canny'); % edge detection
```
#### Lab 4
```octave
bw = imbinarize(i) % thresholding (BW)
%%% color based segmentation
img = imread('4.png');
R = img(:,:,1);
G = img(:,:,2);
B = img(:,:,3);
redness = R - max(G, B);
yellowness = (min(R,G) - B) > 200;  % 200, 250, 10
figure, imshow(img.*uint8(yellowness));
figure, imshow(redness);
%%%%%%%%%%%%%%%%%
i = imread('2.jpg');
R = i(:, :, 1)
G = i(:, :, 2)
B = i(:, :, 3)
redness = max(max(R - max(G,B)))
yellowness = max(max(min(G,R) - B))
greeness = max(max(G-max(G,R)));
if (redness > yellowness && redness > greeness)
fprintf("RED")
elseif (yellowness>redness && yellowness > greeness)
fprintf("YELLOW")
end
%%%%%%%%%%
i = imread('4.jpg');
r = i(:,:,1);
g = i(:,:,2);
b = i(:,:,3);
yellowness = min(r,g) - b;
mask = yellowness >= 30;
mask = imerode(mask,ones(10,10));
[~,num] = bwlabel(mask);
fprintf('Number of coins = %d\n', num);
%%%
%%% edge based segmentation
img = imread('4.png');
i_gray = rgb2gray(img);
e = edge(i_gray, 'canny');
d_e = imdilate(e, ones(3,3)); % to make the white bits bigger
not_e = ~d_e;
[L, num] = bwlabel(not_e); % to segment every componenet
figure, imshow(label2rgb(L)); % to color each one of them
```
#### Lab 6 and 8
```octave
% dilation > make the white pixel bigger
% erosion > make it smaller
% closing > make is smaller too
% opening > seperate figures
% for fingerprints with noise -> 
% rgb2gray then imbinarize then open and close
imfill(i, 'holes'); % to fill the holes
%%%%%%%%%%%%%%%%%%
i = imread('4.jpg');
i = rgb2gray(i);
i = edge(i,"canny");
i = imdilate(i,ones(3,3));
i = imclose(i,strel("disk",15));
i = imerode(i,strel("disk",40));
[l,num] = bwlabel(i)
num
figure, imshow(i)
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
I=imread('TestCase1.png');
I=rgb2gray(I);
I=~I;
[L num]=bwlabel(I);
Circle=zeros(size(L));
Star=zeros(size(L));
Triangle=zeros(size(L));
Rectangle=zeros(size(L));
stats=regionprops(L ,'Extent');
rectangularity=[stats.Extent];
%% Number of Rectangles%%
f=find(rectangularity==1);
numberofrectangles=length(f);
for i=f
    Rectangle(L==i)=true;
    colormap=[1 0 0];
    rectangle_image=label2rgb(Rectangle,colormap,'k');
end
fprintf("Rectangles: %d\n",numberofrectangles);
%% Number of circle %%
f=find(rectangularity>0.6&rectangularity<0.85);
numberofcircles=length(f);
for i=f
    Circle(L==i)=true;
    colormap=[0 1 0];
    circle_image=label2rgb(Circle,colormap,'k');
end
fprintf("Circles: %d\n",numberofcircles);
%% Number of Triangles %%
f=find(rectangularity>0.5&rectangularity<0.6);
numberoftriangles=length(f);
for i=f
    Triangle(L==i)=true;
    colormap=[1 1 0];
    triangle_image=label2rgb(Triangle,colormap,'k');
end
fprintf("Triangles: %d\n",numberoftriangles);
%% Number of stars %%
f=find(rectangularity<0.5);
numberofstars=length(f);
for i=f
    Star(L==i)=true;
    colormap=[0 0 1];
    star_image=label2rgb(Star,colormap,'k');
end
fprintf("Stars: %d\n",numberofstars);
%% Print %%

R= uint8(circle_image+star_image+triangle_image+rectangle_image);
figure, imshow(R), 'Final';
%%%%%%%%%%%%%%%%%%%%%%%
i = rgb2gray(imread("2.jpg"));
i = imbinarize(i);
figure, imshow(~i);
[L,num] = bwlabel(~i);
stats = regionprops(L,"Extent","Area");
rect = [stats.Extent];
recIds = find(rect>0.9);
maxRec = zeros(size(i));
maxArea = 0;
for j=recIds
    area = stats(j).Area;
    if maxArea < area
        maxArea = area
    end
end
for j=recIds
    area = stats(j).Area;
    if maxArea == area
        maxRec(L==j)=1;
    end
end
maxRec = label2rgb(maxRec,[1 0 0],"k");
figure, imshow(maxRec);
```
#### Lab 7
```octave
img = imread('3.png');
[H, W, L] = size(img);
out = zeros(size(img));
for c=1:L
    tmp = im2double(img(:,:,c));
    ft = fft2(tmp);
    sft = fftshift(ft);
    sft(300, 300) = 0;
    sft(300, 500) = 0;
    sft(300, 300) = 0;
    sft(302, 502) = 0;
%     figure, imshow(log(abs(sft)+1), [])
    isft = ifftshift(sft);
    out(:,:,c) = real(ifft2(isft));
end
figure, imshowpair(img, out, 'montage');
%%%%%%%%%%%%%%%%%%%%%%%%%
img = rgb2gray(imread('Images/index.jpg'));
d = double(img);
figure, imshow(d, []);
ft = fft2(d);
sft = fftshift(ft);
figure, imshow(log(abs(sft)+1), []);
filter = zeros(size(d));
[H,W] = size(d);
for i = 1:H
   for j = 1:W
     dis = sqrt((c(1)-i)^2+(c(2)-j)^2);
     if dis <= r
        filter(i,j)=1;
       end
   end
end
figure, imshow(filter,[]);
sft = sft.*filter;
isft = ifftshift(sft);
ift = ifft2(isft);
figure,imshow(real(ift),[]);
```