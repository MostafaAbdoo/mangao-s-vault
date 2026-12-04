#### Lab 2
```octave
I = imread('Jaguar.bmp');
figure, imhist(I(:,:,1)), title('Red Histogram'); % hist for histogram, and 2 for green and 3 for blue
figure, imshow(I), title('Orig Img'); % to show image
R = imresize(I, [NewHeight NewWidth]); % if u want to an operation on two images they have to be in the same size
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