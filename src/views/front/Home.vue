<template>
  <div class="main-content">
    <div style="height: 60px; background-color: #28826b"></div>
    <div style="display: flex">
      <div class="left"></div>
      <div style="width: 66%; background-color: white; height: 2500px">
        <div style="color: #28826b; margin: 15px 0 15px 18px; font-weight: bold; font-size: 20px">主题市场</div>
        <div style="display: flex; margin: 0 25px; height: 550px">
          <div style="flex: 2">
            <div style="display: flex; color: #666666FF; margin: 26px 0" v-for="item in typeData">
              <img :src="item.img" alt="" style="height: 20px; width: 20px">
              <div style="margin-left: 10px; font-size: 14px"><a href="#" @click="navTo('/front/type?id=' + item.id)">{{item.name}}</a></div>
            </div>
          </div>
          <div style="flex: 5; margin-top: 15px">
            <div>
              <el-carousel height="300px" style="border-radius: 10px">
                <el-carousel-item v-for="item in carousel_top"> <!--上面的轮播图-->
                  <img :src="item" alt="" style="width: 100%; height: 300px; border-radius: 10px">
                </el-carousel-item>
              </el-carousel>
            </div>
            <div style="margin-top: 30px; display: flex">
              <div style="flex: 1">
                <el-carousel height="300px" style="border-radius: 10px">
                  <el-carousel-item v-for="item in carousel_left"> <!--左边的轮播图-->
                    <img :src="item" alt="" style="width: 100%; height: 200px; border-radius: 10px">
                  </el-carousel-item>
                </el-carousel>
              </div>
              <div style="flex: 1; margin-left: 5px">
                <el-carousel height="300px" style="border-radius: 10px">
                  <el-carousel-item v-for="item in carousel_right"> <!--右边的轮播图-->
                    <img :src="item" alt="" style="width: 100%; height: 200px; border-radius: 10px">
                  </el-carousel-item>
                </el-carousel>
              </div>
            </div>
          </div>
          <div style="flex: 3; background-color: #F3F3F3FF; margin-top: 15px; margin-left: 15px; border-radius: 10px">
            <div style="text-align: center; margin-top: 30px">
              <img @click="navTo('/front/person')" :src="user.avatar" alt="" style="width: 80px; height: 80px; border-radius: 50%"><!--头像-->
              <div style="margin-top: 10px">你好，{{user.name}}</div>
            </div>
            <div style="margin-top: 20px; padding: 0 15px">
              <img src="@/assets/imgs/right.jpg" alt="" style="height: 150px; width: 100%; border-radius: 20px"><!--头像下的图片-->
            </div>
            <div style="margin: 30px 10px 10px 10px; width: 250px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis">
              <i class="el-icon-bell"></i>
              <span style="font-weight: bold">公告</span>
              <span style="color: #666666;">：{{ top }}</span>
            </div>
            <div style="display: flex; margin-top: 50px">
              <div style="flex: 1; text-align: center">
                <a href="#" @click="navTo('/front/collect')">
                  <img src="@/assets/imgs/收藏.png" alt="" style="height: 25px; width: 25px">
                  <div style="font-size: 13px">我的收藏</div>
                </a>
              </div>
              <div style="flex: 1; text-align: center">
                <a href="#" @click="navTo('/front/cart')">
                  <img src="@/assets/imgs/购物车.png" alt="" style="height: 25px; width: 25px">
                  <div style="font-size: 13px">我的购物车</div>
                </a>
              </div>
              <div style="flex: 1; text-align: center">
                <a href="#" @click="navTo('/front/address')">
                  <img src="@/assets/imgs/店铺.png" alt="" style="height: 25px; width: 25px">
                  <div style="font-size: 13px">我的地址</div>
                </a>
              </div>
              <div style="flex: 1; text-align: center">
                <a href="#" @click="navTo('/front/orders')">
                <img src="@/assets/imgs/订单.png" alt="" style="height: 25px; width: 25px">
                <div style="font-size: 13px">我的订单</div>
                </a>
              </div>
            </div>
          </div>
        </div>
        <div style="margin: 40px 0 0 15px; height: 40px; background-color: #28826b; font-size: 20px; color: white; width: 130px; font-weight: bold; line-height: 40px; text-align: center; border-radius: 20px">热卖商品</div>
        <div style="margin: 10px 5px 0 5px">
          <el-row>
            <el-col :span="5" v-for="item in goodsData">
              <img @click="navTo('/front/detail?id=' + item.id)" :src="item.img" alt="" style="width: 100%; height: 175px; border-radius: 10px; border: #cccccc 1px solid">
              <div style="margin-top: 10px; font-weight: 500; font-size: 16px; width: 180px; color: #000000FF; text-overflow: ellipsis; overflow: hidden; white-space: nowrap;">{{item.name}}</div>
              <div style="margin-top: 5px; font-size: 18px; color: #FF5000FF"> {{item.price}} 元 / {{item.unit}}</div>
            </el-col>
          </el-row>
        </div>
        <div style="margin: 40px 0 0 15px; height: 40px; background-color: #28826b; font-size: 20px; color: white; width: 130px; font-weight: bold; line-height: 40px; text-align: center; border-radius: 20px">猜你喜欢</div>
        <div style="margin: 10px 5px 0 5px">
          <el-row>
            <el-col :span="5" v-for="item in recommendData">
              <img @click="navTo('/front/detail?id=' + item.id)" :src="item.img" alt="" style="width: 100%; height: 175px; border-radius: 10px; border: #cccccc 1px solid">
              <div style="margin-top: 10px; font-weight: 500; font-size: 16px; width: 180px; color: #000000FF; text-overflow: ellipsis; overflow: hidden; white-space: nowrap;">{{item.name}}</div>
              <div style="margin-top: 5px; font-size: 18px; color: #FF5000FF"> {{item.price}} 元 / {{item.unit}}</div>
            </el-col>
          </el-row>
        </div>
        <div style="margin: 40px 0 0 15px; height: 40px; background-color: #28826b; font-size: 20px; color: white; width: 130px; font-weight: bold; line-height: 40px; text-align: center; border-radius: 20px">农产品资讯</div>
        <div style="width: 100%; height: 350px; margin-left: 17px">
          <div style="display: flex; line-height: 70px; height: 48px" v-for="item in informationData">
            <img src="@/assets/imgs/xinwen.png" alt="" style=" margin: 23px 10px 15px 10px; height: 25px; width: 25px">
            <div style="flex: 1; font-size: 17px; width: 0; cursor: pointer;" class="overflowShow" @click="navTo('/front/informationDetail?id=' + item.id)">{{ item.name }}</div>
            <div style="width: 150px; text-align: center; color: #a9a9b8; font-size: 15px">{{ item.time }}</div>
          </div>
        </div>
      </div>
      <div class="right"></div>
    </div>

    <footer>
      <div class="footer-nav">
        <ul>
          <li><a href="">首页</a></li>
          <li><a href="">关于我们</a></li>
          <li><a href="">联系我们</a></li>
          <li><a href="">服务</a></li>
        </ul>
      </div>
      <div class="footer-info">
        <p>© 2024 </p>
        <p>此项目仅用于毕业设计</p>
      </div>
      <div class="footer-social">
        <ul>
          <li><a href=""><i class="fab fa-facebook-f"></i></a></li>
          <li><a href=""><i class="fab fa-twitter"></i></a></li>
          <li><a href=""><i class="fab fa-instagram"></i></a></li>
        </ul>
      </div>
      <div class="footer-contact">
        <p>邮箱：XXXXXXXXXX@qq.com</p>
        <p>电话：XXX-XXXX-XXXX</p>
      </div>
      <div class="footer-back-to-top">
        <a href="#top">返回顶部</a>
      </div>
    </footer>
  </div>
</template>

<script>

export default {

  data() {
    return {
      user: JSON.parse(localStorage.getItem('xm-user') || '{}'),
      typeData: [],
      top: null,
      informationData: [],
      notice: [],
      goodsData: [],
      recommendData: [],
      carousel_top: [
        require('@/assets/imgs/carousel-1.jpg'),
        require('@/assets/imgs/carousel-2.jpg'),
        require('@/assets/imgs/carousel-10.jpg'),
      ],
      carousel_left: [
        require('@/assets/imgs/carousel-4.jpg'),
        require('@/assets/imgs/carousel-5.jpg'),
        require('@/assets/imgs/carousel-6.jpg'),
      ],
      carousel_right: [
        require('@/assets/imgs/carousel-7.jpg'),
        require('@/assets/imgs/carousel-8.jpg'),
        require('@/assets/imgs/carousel-9.jpg'),
      ],
    }
  },
  mounted() {
    this.loadType()
    this.loadNotice()
    this.loadGoods()
    this.loadRecommend()
    this.loadInformation()
  },
  // methods：本页面所有的点击事件或者其他函数定义区
  methods: {
    loadRecommend(){
      this.$request.get('/goods/recommend').then(res => {
        if (res.code === '200') {
          this.recommendData = res.data
        } else {
          this.$message.error(res.msg)
        }
      })
    },
    loadType() {
      this.$request.get('/type/selectAll').then(res => {
        if (res.code === '200') {
          this.typeData = res.data
        } else {
          this.$message.error(res.msg)
        }
      })
    },
    loadNotice() {
      this.$request.get('/notice/selectAll').then(res => {
        this.notice = res.data
        let i = 0
        if (this.notice && this.notice.length) {
          this.top = this.notice[0].content
          setInterval(() => {
            this.top = this.notice[i].content
            i++
            if (i === this.notice.length) {
              i = 0
            }
          }, 2500)
        }
      })
    },
    loadGoods() {
      this.$request.get('/goods/selectTop15').then(res => {
        if (res.code === '200') {
          this.goodsData = res.data
        } else {
          this.$message.error(res.msg)
        }
      })
    },
    loadInformation() {
      this.$request.get('/information/top6').then(res => {
        if (res.code === '200') {
          this.informationData = res.data
        } else {
          this.$message.error(res.msg)
        }
      })
    },
    navTo(url) {
      location.href = url
    },
  }
}
</script>

<style scoped>
.main-content {
  min-height: 100vh;
  /*overflow: hidden;*/
  background-size: 100%;
  background-image: url('@/assets/imgs/img.png');
}
.left {
  width: 17%;
  background-repeat: no-repeat;
  background-image: url('@/assets/imgs/left-img.jpg');
}
.right {
  width: 17%;
  background-repeat: no-repeat;
  background-image: url('@/assets/imgs/right-img.jpg')
}
.el-col-5{
  width: 20%;
  max-width: 20%;
  padding: 10px 10px;
}
/*
/* 底部整体样式 */
footer {
  background-color: #28826b;
  padding: 20px;
  text-align: center;
}

/* 导航链接样式 */
.footer-nav ul {
  list-style-type: none;
  padding: 0;
}

.footer-nav ul li {
  display: inline-block;
  margin-right: 10px;
}

.footer-nav ul li a {
  text-decoration: none;
  color: black;
}

/* 版权信息样式 */
.footer-info {
  margin: 10px 0;
}
/* 2024 */
.footer-info p {
  font-size: 20px;
  color: white;
}

/* 社交媒体链接样式 */
.footer-social ul {
  list-style-type: none;
  padding: 0;
}

.footer-social ul li {
  display: inline-block;
  margin-right: 10px;
}

.footer-social ul li a {
  text-decoration: none;
  color: white;
  font-size: 18px;
}

/* 联系信息样式 */
.footer-contact p {
  font-size: 18px;
  color: white;
  margin: 5px 0;
}

/* 返回顶部按钮样式 */
.footer-back-to-top a {
  text-decoration: none;
  color: black;
  font-size: 15px;
}

.footer-back-to-top a:hover {
  text-decoration: underline;
}

</style>