Welcome to the zp wiki!

References:
* [Heart - Data Bowl](https://www.kaggle.com/c/second-annual-data-science-bowl)
  * [1st Place @ GitHub](https://github.com/woshialex/diagnose-heart)
    * 直接看CNN_A/model.py里面有CNN的结构。
    * 首先我们不是夫妻店啊....（我老婆知道了以后肯定不让我和女性合作project了...) 早期我用传统的segmentation方法做到0.016, 那时候排第5的样子 我发帖找用CNN方法的人合作（这样可以省掉我从头写CNN的麻烦）这个Tencia就说可以和我合作~   我本来觉得做segmentation还可以有好多好多可以做的，后来做了半个月，完全没有改进，我就彻底扔掉了这个方法，一心做CNN （我们用python, theano, lasagne, cuda, 其实也很快的，train 2个小时就收敛了，forcast 10几20秒一个case )了，很快我们的分数就到了0.0105左右，后来又细节上做了很多小的改进，才到in-sample 0.0936（最后我们的test 0.0948). 这个比赛我觉得大方向对了（用CNN predict contour,不是volume）稍微clean up一下 data很容易做到0.011, 之后就是细节了, 细节很浪费时间，我们尝试了很多改进的办法，基本上就是看看那些forecast很差的case, 然后想想如何解决这类case. 到后期我们领先挺多的，最后2周我们就清理代码，等着最后结果了。这是我做kaggle最有把握的一次。很多比赛到后期大家的间隔都是noise运气成分太大。 赢了特别开心，估计以后难得花那么多时间去认真做一个比赛。
  * [2nd Place @ GitHub](https://github.com/317070/kaggle-heart)
  * [总结一下kaggle比赛](https://www.mitbbs.com/article_t1/Programming/31472509_0_1.html)