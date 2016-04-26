在上一篇[文章](http://www.danvk.org/2015/01/07/finding-blocks-of-text-in-an-image-using-python-opencv-and-numpy.html)中，我介绍了一种方法从图片中提取只包含文本的那部分。最终的效果如下：
![](http://www.danvk.org/images/ocropus/start.png)

In the last post, I described a way to crop an image down to just the part containing text. The end product was something like this:
![](http://www.danvk.org/images/ocropus/start.png)

在本文里，我会介绍如何使用[](https://github.com/tmbdev/ocropy)来从图片中提取文本。纯文本和文本对应的图片相比优势多多：你可以对其进行搜索，可以用更简洁的方式存储，也可以调整成更加适合WEB UI的格式。

In this post, I'll explain how to extract text from images like these using the Ocropus OCR library. Plain text has a number of advantages over images of text: you can search it, it can be stored more compactly and it can be reformatted to fit seamlessly into web UIs.

我不想过多介绍为何从众多类似的库中选择了Ocropus的原因，比如 Tesseract。主旨大体如下：
1.更加透明
2.更加可hackable
3.针对字符切割问题更加健壮

I don't want to get too bogged down in the details of why I went with Ocropus over its more famous cousin, Tesseract, at famous cousin, Tesseract, at least not in this post. The gist is that I found it to be:
1. more transparent about what it was doing.
2. more hackable
3. more robust to character segmentation issues

本文会有点长，但图片也很多，坚持住。

This post is a bit long, but there are lots of pictures to help you get through it. Be strong!


## Ocropus

Ocropus 中包含了大量的工具，供从扫描后得到的图片中提取文本信息。基本的流程如下所示：
![](http://www.danvk.org/images/ocropus/ocropus-pipeline.png)

Ocropus (or Ocropy) is a collection of tools for extracting text from scanned images. The basic pipeline looks like this:
![](http://www.danvk.org/images/ocropus/ocropus-pipeline.png)

本文中会介绍这些步骤，但首先我们要安装好Ocropus！

I'll talk about each of these steps in this post. But first, we need to install Ocropus!

