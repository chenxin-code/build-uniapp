<template>
  <view class="samsara">
    <view class="hud">
      <view class="hud-btn" @click="buyKeys(10, 1)">花费 10 QB 购买 1 把钥匙</view>
      <view class="hud-btn" @click="buyKeys(100, 11)">花费 100 QB 购买 11 把钥匙</view>
      <view class="info-bar">
        <view class="info-btn" @click="openInfo('cost')">每抽钥匙消耗</view>
        <view class="info-btn" @click="openInfo('odds')">当前中奖概率</view>
      </view>
    </view>

    <view class="stage">
      <view class="grid">
        <view
          v-for="(cell, i) in cells"
          :key="cell.id"
          class="cell"
          :style="{ gridRow: cell.row + 1, gridColumn: cell.col + 1 }"
          :class="{
            'is-active': sweepIndex === i,
            'is-win': cell.drawn && lastWonId === cell.id,
            'is-drawn': cell.drawn && lastWonId !== cell.id
          }">
          <view class="cell-inner">
            <!-- 图挂了（404／断网）就整块不占位，只留名字和概率 -->
            <image
              v-if="cell.img && !badPics.has(cell.img)"
              class="pic"
              :src="cell.img"
              :alt="cell.name"
              mode="aspectFit"
              @error="onPicError(cell.img)" />
            <view class="name">{{ cell.name }}</view>
            <view class="meta">
              <!-- 出池后概率恒为 0，这一行直接换成角标 -->
              <text v-if="cell.drawn" class="stamp">已抽中</text>
              <text v-else class="odds">{{ oddsText(cell) }}</text>
              <!-- 顶级格开抽前必须从弹框里选一个，抽中后锁死 -->
              <view
                v-if="cell.selectable && !cell.drawn"
                class="picker"
                :class="{ 'is-disabled': busy }"
                @click="!busy && openPick(cell)">
                {{ cell.pickId ? '更换' : '选择' }}
              </view>
            </view>
          </view>
          <view v-if="cell.drawn && lastWonId === cell.id" class="burst"></view>
        </view>

        <view class="core">
          <view v-if="!finished" class="cost">
            第 <text class="cost-num">{{ drawCount + 1 }}</text> 抽，消耗钥匙 <text class="cost-num">{{ costNow }}</text> 把
          </view>
          <view class="draw-btn" :class="{ 'is-off': !readyToDraw }" @click="draw()">
            {{ busy ? '抽奖中…' : (finished ? '本轮已抽完' : (pickedAll ? '点击抽奖' : '请先自选武器')) }}
          </view>
          <view class="keys">
            <text class="keys-label">剩余钥匙</text>
            <text class="keys-num">{{ keys }}</text>
            <text class="keys-unit">把</text>
          </view>
          <view class="spent">
            <text class="spent-label">已花费</text>
            <text class="spent-num">{{ spentQB }}</text>
            <text class="spent-unit">QB</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 说明弹窗 -->
    <view v-if="infoVisible" class="dialog-overlay" @click="infoVisible = false">
      <view class="dialog-container" @click.stop>
        <view class="dialog-header">
          <text class="dialog-title">{{ infoMode === 'cost' ? '每抽钥匙消耗' : '当前中奖概率' }}</text>
        </view>
        <view class="dialog-body">
          <template v-if="infoMode === 'cost'">
            <view class="info-note">钥匙消耗按斐波那契递增，后一抽等于前两抽之和。</view>
            <view class="info-table">
              <view class="info-row info-head">
                <text class="info-cell">抽数</text>
                <text class="info-cell num">本抽消耗</text>
                <text class="info-cell num">累计</text>
              </view>
              <view v-for="r in costRows" :key="r.draw" class="info-row">
                <text class="info-cell">第 {{ r.draw }} 抽</text>
                <text class="info-cell num">{{ r.cost }} 把</text>
                <text class="info-cell num">{{ r.total }} 把</text>
              </view>
            </view>
          </template>
          <template v-else>
            <view class="info-note">概率按当前剩余奖池实时归一，抽中即出池。</view>
            <view class="info-table">
              <view class="info-row info-head">
                <text class="info-cell">奖品</text>
                <text class="info-cell num">权重</text>
                <text class="info-cell num">本抽概率</text>
              </view>
              <view v-for="r in oddsRows" :key="r.id" class="info-row" :class="{ 'is-out': r.drawn }">
                <text class="info-cell">{{ r.name }}</text>
                <text class="info-cell num">{{ r.weight }}</text>
                <text class="info-cell num">{{ r.odds }}</text>
              </view>
            </view>
          </template>
        </view>
        <view class="dialog-footer">
          <view class="dialog-btn" @click="infoVisible = false">关 闭</view>
        </view>
      </view>
    </view>

    <!-- 选奖品弹窗 -->
    <view v-if="pickVisible" class="dialog-overlay" @click="pickVisible = false">
      <view class="dialog-container" @click.stop>
        <view class="dialog-header">
          <text class="dialog-title">{{ pickCell ? pickCell.groupName : '' }}</text>
        </view>
        <view class="dialog-body">
          <view class="info-note">这一格的中奖概率固定为 {{ pickCell ? oddsText(pickCell) : '' }}，选择哪个奖品都不改概率。</view>
          <view class="pick-list">
            <view
              v-for="opt in pickOptions"
              :key="opt.id"
              class="pick-item"
              :class="{ 'is-current': pickCell && opt.id === pickCell.pickId }"
              @click="choose(opt)">
              <image
                v-if="!badPics.has(opt.img)"
                class="pick-pic"
                :src="opt.img"
                :alt="opt.name"
                mode="aspectFit"
                @error="onPicError(opt.img)" />
              <text class="pick-name">{{ opt.name }}</text>
            </view>
          </view>
        </view>
        <view class="dialog-footer">
          <view class="dialog-btn" @click="pickVisible = false">关 闭</view>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
/*
 * CF 轮回式抽奖：外圈 12 格奖池 + 中央 2×2 抽奖区。
 * 规则：抽中即从池子里摘掉（不重复）、总次数封顶、
 * 两个王者/传说格各有一组候选且开抽前必须选完、
 * 每一抽的钥匙消耗按斐波那契递增。
 */

const TOTAL = 12;
// 端游「王者的轮回」12 抽的真实消耗档位：后一抽等于前两抽之和，全清共 608 把
const COST_LADDER = [1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233];
const START_KEYS = 0;

// 两个自选格各自一组候选，互不重叠；下标和 RING 末尾两格一一对应。
// 权重挂在组上而不是候选上：这一格的中奖概率是定死的，选择哪个只换名字和图。
const TOP_GROUPS = [
  {
    name: '王者武器',
    weight: 2,
    options: [
      { id: 'C0748', name: '王者之心', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C0748.png' },
      { id: 'C1446', name: '王者之翼', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C1446.png' },
      { id: 'C0886', name: '王者之魄', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C0886.png' },
      { id: 'C5291', name: '王者之势', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C5291.png' },
      { id: 'C1050', name: '王者之怒', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C1050.png' },
      { id: 'C9976', name: '王者之决', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C9976.png' },
    ],
  },
  {
    name: '传说武器',
    weight: 1,
    options: [
      { id: 'C6481', name: '传说灵眸', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C6481.png' },
      { id: 'W9024', name: '传说圣耀', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/W9024.png' },
      { id: 'C8506', name: '传说圣灵', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C8506.png' },
      { id: 'C6480', name: '传说幽瞳', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C6480.png' },
      { id: 'W9026', name: '传说炽阳', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/W9026.png' },
      { id: 'C9289', name: '传说暗裔', img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C9289.png' },
    ],
  },
];

// weight 是该档位的相对权重，抽时按剩余奖品重新归一。
// 条数必须等于 RING.length - 2（顶级格另算）
const PRIZE_SEED = [
  { id: 'polc19', name: '属性变更券×5', weight: 300, img: 'https://game.gtimg.cn/images/actdaoju/cp/a20261113sylyqmcf/polc19.png' },
  { id: 'polc16', name: '交易专用钥匙×5', weight: 300, img: 'https://game.gtimg.cn/images/actdaoju/cp/a20261113sylyqmcf/polc16.png' },
  { id: 'C0939', name: '毛瑟-天秤座', weight: 30, img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C0939.png' },
  { id: 'C0881', name: 'M240B-苍雷', weight: 30, img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C0881.png' },
  { id: 'C1188', name: '沙鹰-天神', weight: 10, img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C1188.png' },
  { id: 'C0548', name: '屠龙', weight: 8, img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C0548.png' },
  { id: 'C1283', name: 'AN94-超新星', weight: 6, img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C1283.png' },
  { id: 'C2093', name: 'AWM-裁决', weight: 4, img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C2093.png' },
  { id: 'C9482', name: 'Scar Light-白虎', weight: 2, img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C9482.png' },
  { id: 'C3351', name: 'M200-幻神', weight: 1.5, img: 'https://mcdn.gtimg.com/bbcdn/cf/serial/C3351.png' },
];

// 12 个格子按顺时针编号，中央 2×2 留给抽奖区，所以环序不能按行优先排
const RING = [
  [0, 0], [0, 1], [0, 2], [0, 3],
  [1, 3], [2, 3], [3, 3],
  [3, 2], [3, 1], [3, 0],
  [2, 0], [1, 0],
];

const buildCells = () => {
  const list = [];
  for (let i = 0; i < RING.length; i++) {
    const [r, c] = RING[i];
    // 最后两格是自选格：概率一开始就定死，只是还没决定放哪个奖品
    if (i >= RING.length - 2) {
      const group = TOP_GROUPS[i - (RING.length - 2)];
      list.push({
        id: 'top-slot-' + i, row: r, col: c,
        name: group.name, groupName: group.name,
        weight: group.weight, img: '',
        selectable: true, pickId: null, options: group.options,
        drawn: false,
      });
    } else {
      const seed = PRIZE_SEED[i];
      list.push({
        id: seed.id, row: r, col: c,
        name: seed.name, weight: seed.weight, img: seed.img,
        selectable: false, pickId: null, drawn: false,
      });
    }
  }
  return list;
};

export default {
  data() {
    return {
      cells: buildCells(),
      keys: START_KEYS,
      // 只统计购买花掉的 QB，抽奖本身扣的是钥匙不再计一次
      spentQB: 0,
      busy: false,
      sweepIndex: -1,
      lastWonId: '',
      // 按 URL 记挂掉的图：格子和选奖品弹框共用同一批地址，一处失败两处都不占位
      badPics: new Set(),
      pickVisible: false,
      pickCell: null,
      infoVisible: false,
      infoMode: 'cost',
      timers: [],
    };
  },
  computed: {
    remainCount() {
      return this.cells.filter(c => !c.drawn).length;
    },
    finished() {
      return this.remainCount === 0;
    },
    // 已抽出的个数就是本抽的下标，消耗直接由 cells 派生
    drawCount() {
      return TOTAL - this.remainCount;
    },
    costNow() {
      return COST_LADDER[this.drawCount];
    },
    pickedAll() {
      return this.cells.every(c => !c.selectable || !!c.pickId);
    },
    // 钥匙不足不算「不能点」，只算「点了要提示」，所以不进这里的禁用条件
    readyToDraw() {
      return this.pickedAll && !this.busy && !this.finished;
    },
    pickOptions() {
      return this.pickCell ? this.pickCell.options : [];
    },
    // 消耗表：第 n 抽、本抽消耗、累计消耗
    costRows() {
      let acc = 0;
      return COST_LADDER.map((c, i) => {
        acc += c;
        return { draw: i + 1, cost: c, total: acc };
      });
    },
    // 概率表：每个格一行，已抽中的打灰显示 0%
    oddsRows() {
      return this.cells.map(c => ({
        id: c.id, name: c.name,
        weight: c.weight, drawn: c.drawn, odds: this.oddsText(c),
      }));
    },
  },
  onUnload() {
    this.timers.forEach(id => clearTimeout(id));
    this.timers = [];
  },
  methods: {
    later(fn, ms) {
      const id = setTimeout(fn, ms);
      this.timers.push(id);
      return id;
    },
    tip(msg, title) {
      return new Promise(resolve => {
        uni.showModal({
          title,
          content: msg,
          showCancel: false,
          confirmText: '确定',
          success: () => resolve(),
          fail: () => resolve(),
        });
      });
    },
    onPicError(url) {
      this.badPics.add(url);
    },
    /**
     * 顶级格选奖品：把选中项的字段直接写回格子本身，概率不动（权重是格的，不是奖品的）。
     */
    applyPick(cell, optId) {
      const opt = cell.options.find(o => o.id === optId);
      if (!opt) return;
      cell.pickId = opt.id;
      cell.name = opt.name;
      cell.img = opt.img;
    },
    openPick(cell) {
      this.pickCell = cell;
      this.pickVisible = true;
    },
    choose(opt) {
      this.applyPick(this.pickCell, opt.id);
      this.pickVisible = false;
    },
    oddsText(cell) {
      const pool = this.cells.filter(c => !c.drawn);
      const total = pool.reduce((sum, c) => sum + c.weight, 0);
      if (!total || cell.drawn) return '0%';
      const self = pool.find(c => c.id === cell.id);
      return self ? ((self.weight / total) * 100).toFixed(1) + '%' : '0%';
    },
    pickWinner() {
      const pool = this.cells.filter(c => !c.drawn);
      const total = pool.reduce((sum, c) => sum + c.weight, 0);
      let roll = Math.random() * total;
      for (const cell of pool) {
        roll -= cell.weight;
        if (roll <= 0) return cell;
      }
      return pool[pool.length - 1];
    },
    /**
     * 跑马灯：从上一次停下的格子接着转，随机连转 1～4 圈落到目标格，
     * 前面匀速，最后随机 5～8 步逐级拉开间隔做「减速停格」。
     */
    sweepTo(targetIndex, done) {
      const laps = 1 + Math.floor(Math.random() * 4);
      const from = this.sweepIndex < 0 ? 0 : this.sweepIndex;
      const dist = (targetIndex - from + RING.length) % RING.length;
      const steps = RING.length * laps + dist;
      // 刹车距离也随机，但兜一道：圈少时别把整趟都变成减速
      const brake = Math.min(5 + Math.floor(Math.random() * 4), steps - 3);
      let step = 0;
      const tick = () => {
        this.sweepIndex = (from + step) % RING.length;
        step++;
        if (step > steps) {
          done();
          return;
        }
        const left = steps - step;
        this.later(tick, left > brake ? 50 : 50 + (brake - left) * 45);
      };
      tick();
    },
    draw() {
      if (!this.readyToDraw) return;
      if (this.keys < this.costNow) {
        this.tip(`钥匙不足，本抽需要 ${this.costNow} 把，还差 ${this.costNow - this.keys} 把`, '钥匙不足');
        return;
      }
      this.busy = true;
      // 上一轮的中奖高亮一开抽就收掉
      this.lastWonId = '';
      this.keys -= this.costNow;
      const winner = this.pickWinner();
      this.sweepTo(this.cells.indexOf(winner), () => {
        winner.drawn = true;
        this.lastWonId = winner.id;
        // 停格后半秒再弹框，busy 这段时间不落下来，免得连点把中奖框盖掉
        this.later(() => {
          this.busy = false;
          // 收尾提示等中奖框关掉再弹
          this.tip(`抽中「${winner.name}」`, '恭喜中奖').then(() => {
            if (this.finished) this.tip(`本轮 ${TOTAL} 个奖品已全部抽完，刷新页面重开一轮`, '本轮已抽完');
          });
        }, 500);
      });
    },
    /** QB 买钥匙：10 QB 一把，100 QB 十一把（多送一把） */
    buyKeys(qb, count) {
      this.keys += count;
      this.spentQB += qb;
      this.tip(`花费 ${qb} QB 购买 ${count} 把钥匙`, '购买成功');
    },
    openInfo(mode) {
      this.infoMode = mode;
      this.infoVisible = true;
    },
  },
};
</script>

<style lang="less" scoped>
.samsara {
  max-width: 480px;
  margin: 0 auto;
  padding: 14px 12px 24px;
  box-sizing: border-box;
  color: #e8e2d5;
}

.hud {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
  margin-bottom: 14px;
}

.hud-btn {
  flex: 1 1 160px;
  max-width: 210px;
  padding: 10px 12px;
  text-align: center;
  font-size: 13px;
  color: #42b983;
  background: #f0f9eb;
  border: 1px solid #b3e19d;
  border-radius: 6px;
  cursor: pointer;
}

.hud-btn:active {
  background: #e1f3d8;
}

.info-bar {
  width: 100%;
  display: flex;
  justify-content: center;
  gap: 10px;
}

.info-btn {
  padding: 6px 12px;
  font-size: 12px;
  color: #909399;
  background: #f4f4f5;
  border: 1px solid #d3d4d6;
  border-radius: 5px;
  cursor: pointer;
}

.info-btn:active {
  background: #e9e9eb;
}

.stage {
  display: flex;
  justify-content: center;
}

.grid {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  grid-template-rows: repeat(4, 92px);
  gap: 6px;
  padding: 8px;
  border-radius: 14px;
  background: radial-gradient(circle at 50% 40%, #2a2118 0%, #171310 70%);
  border: 1px solid #4a3c28;
  box-sizing: border-box;
}

.cell {
  position: relative;
  border-radius: 10px;
  overflow: hidden;
  background: linear-gradient(180deg, #262019, #1a1613);
  border: 1px solid #443724;
  transition: transform 0.15s ease, box-shadow 0.15s ease, opacity 0.2s ease;
}

.cell-inner {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  padding: 4px;
  box-sizing: border-box;
  text-align: center;
  overflow: hidden;
}

/* 官方道具图是 675×300 的横图，框按比例放宽并用 aspectFit，整张图才不会被裁掉 */
.pic {
  width: 60px;
  height: 27px;
  max-width: 100%;
  border-radius: 4px;
  background: #241f18;
}

.name {
  font-size: 11px;
  line-height: 1.2;
  color: #efe6d2;
}

.meta {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  font-size: 10px;
}

.odds {
  color: #6f6450;
}

.stamp {
  font-size: 9px;
  padding: 1px 4px;
  border-radius: 3px;
  background: rgba(0, 0, 0, 0.55);
  color: #7d7361;
  border: 1px solid #4a4133;
}

.picker {
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  line-height: 12px;
  background: #201b15;
  color: #d9cfae;
  border: 1px solid #55472f;
  border-radius: 4px;
  padding: 3px 6px;
  cursor: pointer;
}

.picker:not(.is-disabled):active {
  border-color: #f2c14e;
  color: #ffd97a;
}

/* 转圈期间锁定：中奖格已经定死，这时候还能换奖品就说不通了 */
.picker.is-disabled {
  cursor: default;
  opacity: 0.45;
}

.cell.is-drawn {
  opacity: 0.42;
  filter: grayscale(0.7);
}

.cell.is-active {
  transform: translateY(-2px);
  border-color: #f2c14e;
  box-shadow: 0 0 0 1px #f2c14e, 0 0 18px rgba(242, 193, 78, 0.45);
}

.cell.is-win {
  border-color: #ffd97a;
  box-shadow: 0 0 0 2px #ffd97a, 0 0 26px rgba(255, 217, 122, 0.6);
}

/* 停格闪光：一次性光晕，动画结束就靠 display 收掉 */
.burst {
  position: absolute;
  left: -40%;
  top: -40%;
  right: -40%;
  bottom: -40%;
  background: radial-gradient(circle, rgba(255, 226, 143, 0.55) 0%, rgba(255, 226, 143, 0) 60%);
  animation: burst 0.9s ease-out 1 forwards;
  pointer-events: none;
}

@keyframes burst {
  from {
    opacity: 0.9;
    transform: scale(0.6);
  }
  to {
    opacity: 0;
    transform: scale(1.15);
  }
}

.core {
  grid-row: 2 / 4;
  grid-column: 2 / 4;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border-radius: 10px;
  background: linear-gradient(180deg, rgba(80, 60, 30, 0.35), rgba(30, 24, 18, 0.6));
  border: 1px dashed #5a4a2e;
}

.keys,
.spent {
  display: flex;
  align-items: baseline;
  gap: 2px;
}

.keys-num,
.spent-num {
  font-weight: 700;
  color: #ffd97a;
  line-height: 1;
}

.keys-label,
.spent-label,
.keys-unit,
.spent-unit {
  font-size: 11px;
  color: #9c8f74;
}

.cost {
  font-size: 11px;
  color: #8b8069;
}

.cost-num {
  font-weight: 700;
  color: #ffd97a;
}

.draw-btn {
  width: calc(100% - 20px);
  max-width: 180px;
  height: 40px;
  line-height: 40px;
  text-align: center;
  border-radius: 6px;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 2px;
  color: #fff4e0;
  cursor: pointer;
  background: linear-gradient(180deg, #e0463d, #a3231d);
  box-shadow: 0 3px 0 #7d1a15, 0 0 16px rgba(224, 70, 61, 0.35);
  transition: transform 0.08s ease, box-shadow 0.08s ease;
}

.draw-btn:not(.is-off):active {
  transform: translateY(2px);
  box-shadow: 0 1px 0 #7d1a15;
}

.draw-btn.is-off {
  cursor: not-allowed;
  filter: grayscale(0.6) brightness(0.7);
}

/* 弹窗样式 */
.dialog-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 999;
}

.dialog-container {
  width: 90%;
  max-width: 420px;
  max-height: 80vh;
  background-color: #fff;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.dialog-header {
  padding: 14px 16px;
  border-bottom: 1px solid #ebeef5;
  text-align: center;
}

.dialog-title {
  font-size: 16px;
  font-weight: 600;
  color: #303133;
}

.dialog-body {
  flex: 1;
  padding: 14px 16px;
  overflow-y: auto;
  box-sizing: border-box;
}

.dialog-footer {
  padding: 10px 16px;
  border-top: 1px solid #ebeef5;
  display: flex;
  justify-content: center;
}

.dialog-btn {
  padding: 7px 22px;
  background-color: #fff;
  color: #606266;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.dialog-btn:active {
  color: #42b983;
  border-color: #42b983;
}

.info-note {
  font-size: 12px;
  color: #8b8069;
  margin-bottom: 10px;
}

.info-table {
  width: 100%;
}

.info-row {
  display: flex;
  border-bottom: 1px solid #eee;
}

.info-head .info-cell {
  color: #8b8069;
  font-weight: 500;
}

.info-cell {
  flex: 1;
  padding: 6px 8px;
  font-size: 13px;
  color: #606266;
}

.info-cell.num {
  text-align: right;
}

.info-row.is-out .info-cell {
  color: #9c8f74;
  text-decoration: line-through;
}

.pick-list {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 8px;
}

.pick-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  padding: 8px 4px;
  border-radius: 8px;
  border: 1px solid #e5e0d2;
  background: #fff;
  cursor: pointer;
}

.pick-item.is-current {
  border-color: #e0463d;
  background: #fff8f0;
}

.pick-pic {
  width: 84px;
  height: 38px;
  max-width: 100%;
}

.pick-name {
  font-size: 12px;
  color: #3a3226;
  text-align: center;
}
</style>
