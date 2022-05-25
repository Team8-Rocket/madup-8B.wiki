```ts
import dayjs from 'dayjs'
import isSameOrAfter from 'dayjs/plugin/isSameOrAfter'
import isSameOrBefore from 'dayjs/plugin/isSameOrBefore'

import styles from './mediaStatus.module.scss'
import CHANNEL_DATA from 'assets/json/wanted_FE-media-channel-data-set.json'

import Table from './Table'
import MediaChart from './MediaChart'

dayjs.extend(isSameOrAfter)
dayjs.extend(isSameOrBefore)

interface Props {
  startDate: string
  endDate: string
}

// {
//   cost: {
//     total:
//     facebook:
//     google:
//     kakao:
//   },
//   click: {
//     total:
//     facebook:
//     google:
//     kakao:
//   },
//   imp: {
//     total:
//     facebook:
//     google:
//     kakao:
//   },
//   roas: {
//     total:
//     facebook:
//     google:
//     kakao:
//   }
// }

// data={filteredData.cost.facebook / filteredData.cost.total * 100}

const MediaStatus = ({ startDate, endDate }: Props) => {
  const filteredData = CHANNEL_DATA.reduce((acc: any, cur: any) => {
    if (dayjs(cur.date).isSameOrAfter(startDate) && dayjs(cur.date).isSameOrBefore(endDate)) {
      // 광고비
      // acc.cost.total = (acc.cost.total || 0) + cur.cost
      acc.cost.total = 0
      acc.cost[cur.channel] = (acc.cost[cur.channel] || 0) + cur.cost
      // acc.cost = {
      //   ...acc.cost,
      //   total: (acc.cost?.total || 0) + cur.cost,
      //   [cur.channel]: (acc.cost[cur.channel] || 0) + cur.cost,
      // }
      // 매출
      acc.revenue = {
        ...acc.revenue,
        total: (acc.revenue?.total || 0) + cur.roas * cur.cost * 0.01,
        [cur.channel]: (acc[cur.channel].revenue || 0) + cur.roas * cur.cost * 0.01,
      }
      // ROAS
      acc.roas = {
        ...acc.roas,
        total: (acc.roas?.total || 0) + cur.roas,
        [cur.channel]: (acc[cur.channel].roas || 0) + cur.roas,
      }
      // 노출수
      acc.imp = {
        ...acc.imp,
        total: (acc.imp?.total || 0) + cur.imp,
        [cur.channel]: (acc[cur.channel].imp || 0) + cur.imp,
      }
      // 클릭수
      acc.click = {
        ...acc.click,
        total: (acc.click?.total || 0) + cur.click,
        [cur.channel]: (acc[cur.channel].click || 0) + cur.click,
      }
      // 전환수
      acc.cv = {
        ...acc.cv,
        total: (acc.cv?.total || 0) + cur.cvr * cur.click * 0.01,
        [cur.channel]: (acc[cur.channel].cv || 0) + cur.cvr * cur.click * 0.01,
      }
      // 클릭율
      acc.ctr = {
        ...acc.ctr,
        total: (acc.ctr?.total || 0) + cur.ctr,
        [cur.channel]: (acc[cur.channel].ctr || 0) + cur.ctr,
      }
      // 클릭당 비용
      acc.ctc = {
        ...acc.ctc,
        total: (acc.ctc.total || 0) + cur.ctc,
        [cur.channel]: (acc[cur.channel].ctc || 0) + cur.ctc,
      }
    }
    return acc
  }, {})

  console.log(filteredData)
  return (
    <div className={styles.mediaContainer}>
      <div className={styles.mediaTitle}>매체현황</div>
      <div className={styles.mediaContent}>
        <MediaChart startDate={startDate} endDate={endDate} />
        <Table startDate={startDate} endDate={endDate} />
      </div>
    </div>
  )
}

export default MediaStatus
```