---
title: Go Programmer Interview and Exam Handbook
---

<img src="assets/cover.png" alt="logo" height="480" align="right" style="margin: 5px; margin-bottom: 20px;" />

# Go Programmer Interview and Exam Handbook

_Author_: [Rao Quancheng](https://qcrao.com), [Changkun Ou](https://changkun.de), Chu Qin, and others<br/>
_ISBN_: 978-7-111-70242-9<br/>
_Publisher_: [China Machine Press](http://cmpbook.com)<br/>

## Purchase Links

- [JD.com](https://item.jd.com/13128125.html)
- [Dangdang](http://product.dangdang.com/29390290.html)
- [Tmall](https://s.click.taobao.com/Nb3Q9Zu)

## About This Site

This site contains part of the content from the printed book, selected updates to the printed content, and errata.
We recommend readers purchase the physical book and use it together with this site.

## To the Reader

Go has shown excellent development efficiency and server-side performance in recent years, and its popularity has grown quickly. Many large companies in China and abroad are using Go at scale. Google goes without saying as the birthplace of Go; other companies such as Meta (Facebook), Uber, Tencent, ByteDance, Zhihu, and Maimai are also embracing and shifting to Go. There are also many well-known open source projects written in Go, such as k8s, docker, etcd, and consul, each of which is a household name.

As market demand for Go developers keeps increasing, many engineers have moved from other languages such as PHP, C++, and Java into the Go ecosystem. Because of Go's characteristics and advantages, these engineers can write code with good performance. However, without a deep and systematic understanding of Go's internals, in some scenarios they cannot quickly locate problems or optimize performance.

Some people say that the language is not important and that architecture and technology choices are what matter. I do not fully agree. Architecture and tech choices are important, but the language is what developers work with every day. Knowing how to use it is far from enough; only by using it well and understanding the "why" can you fully realize its power.

Over the past one or two years, I have published many articles about reading Go source code in Chinese forums, and that was also part of the research for this book. Through reading source code, running experiments, and asking experts, my understanding of Go has gradually deepened. When I read other articles, I often find them very simple now. Why can I grasp these topics? Because I have studied them and understand the principles, so I also know what you want to say.

Finally, whether you are an interviewer or a candidate, this book can help you. In addition to interview preparation, it is useful for every Go programmer, helping you truly level up your Go skills.

## Acknowledgements

During the writing of this book, I had many discussions with the co-author [Changkun Ou](https://changkun.de). He has a deep understanding of Go and is also a Go Contributor. Those exchanges helped me understand many topics more deeply, and I am very grateful. I learned a lot from the [Go Night Reading Community](https://talkgo.org) talks. I also served as an instructor and shared several Go-related sessions, and many audience members found them helpful. Teaching is the best way to learn, and I gained the most. Thanks to the initiator of Go Night Reading [Mai Yang](https://maiyang.me) and SIG members [Eddycjy](https://github.com/EDDYCJY/blog) and [Aofei](https://aofei.com). I also had many conversations with bloggers in the Go community, such as [Cao Da](http://xargin.com) and [Draven](https://draveness.me), and gained a lot from them. In the last two years, I have published many articles in "Code Farmers' Peach Blossom Land", which has given me strong encouragement from readers and keeps me writing. Thank you.

## Communication and Errata

We maintain an [errata list](errata) for the published content to help resolve reader confusion.
Readers can also discuss issues about the book content in the book's [GitHub repository](https://github.com/golang-design/go-questions)
or report and submit errors in the book.

We welcome you to open [Issues](https://github.com/golang-design/go-questions/issues/new/choose) or submit [Pull Requests](https://github.com/golang-design/go-questions/compare) on GitHub.

We also welcome you to follow the "Code Farmers' Peach Blossom Land" official account to learn with more people:

<img src="assets/qrcode.jpg" alt="logo" height="350" style="margin: 5px; margin-bottom: 20px;" />

## Other Technical Sharing Videos by the Authors

| Topic | Author | Watch Links |
|:----|:------|:--------|
| [Go defer and escape analysis](https://talkgo.org/t/topic/52) | Rao Quancheng | [YouTube](https://www.youtube.com/watch?v=-FtBBx44E3g&list=PLe5svQwVF1L5bNxB0smO8gNfAZQYWdIpI), [Bilibili](https://www.bilibili.com/video/BV1pb411v7m7) |
| [Go map source code reading](https://talkgo.org/t/topic/63) | Rao Quancheng | [YouTube](https://www.youtube.com/watch?v=P2v3kvztWU0&list=PLe5svQwVF1L5bNxB0smO8gNfAZQYWdIpI), [Bilibili](https://www.bilibili.com/video/BV1Q4411W7MR) |
| [Go Scheduler source code reading](https://talkgo.org/t/topic/97) | Rao Quancheng | [YouTube](https://www.youtube.com/watch?v=B-ozWjqnX24&list=PLe5svQwVF1L5bNxB0smO8gNfAZQYWdIpI), [Bilibili](https://www.bilibili.com/video/BV1SE411L7LU) |
| [Go channel & select source code reading](https://talkgo.org/t/topic/75) | Changkun Ou | [YouTube](https://www.youtube.com/watch?v=d7fFCGGn0Wc&list=PLe5svQwVF1L5bNxB0smO8gNfAZQYWdIpI), [Bilibili](https://www.bilibili.com/video/BV1g4411R7p5) |
| [CSP: understanding sequential processes communicating](https://talkgo.org/t/topic/85) | Changkun Ou | [YouTube](https://www.youtube.com/watch?v=Z8ZpWVuEx8c&list=PLe5svQwVF1L5bNxB0smO8gNfAZQYWdIpI), [Bilibili](https://www.bilibili.com/video/BV1wE411q7G9) |
| [Concurrency bugs in real-world Go programs](https://talkgo.org/t/topic/78) | Changkun Ou | [YouTube](https://www.youtube.com/watch?v=WZUii-Czaps&list=PLe5svQwVF1L5bNxB0smO8gNfAZQYWdIpI), [Bilibili](https://www.bilibili.com/video/BV1SJ411w7Ue) |
| [Go 1.14 time.Timer source analysis](https://talkgo.org/t/topic/93) | Changkun Ou | [YouTube](https://www.youtube.com/watch?v=XJx0eTP-y9I&list=PLe5svQwVF1L5bNxB0smO8gNfAZQYWdIpI), [Bilibili](https://www.bilibili.com/video/BV1nJ411j7bU) |
| [Go 2 generics preview](https://talkgo.org/t/topic/99) | Changkun Ou | [YouTube](https://youtu.be/E16Y6bI2S08), [Bilibili](https://www.bilibili.com/video/BV1k7411R7ya/) |
| [Reliable performance testing for Go programs](https://talkgo.org/t/topic/102) | Changkun Ou | [YouTube](https://youtu.be/RXM9cDzWZME), [Bilibili](https://www.bilibili.com/video/BV1ae411x7dM) |
| [Go 1.18 generics](https://talkgo.org/t/topic/3582) | Changkun Ou | [YouTube](https://youtu.be/ICcss3KKq_0), [Bilibili](https://www.bilibili.com/video/BV1244y1A7BM/) |
