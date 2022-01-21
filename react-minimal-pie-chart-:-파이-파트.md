# 파이차트

[npm 링크](https://www.npmjs.com/package/react-minimal-pie-chart)

### 파이차트 사용법
```javascript
import { PieChart } from 'react-minimal-pie-chart';

const data = [
    { title: 'One', value: 10, color: '#E38627' },
    { title: 'Two', value: 15, color: '#C13C37' },
    { title: 'Three', value: 20, color: '#6A2135' },
]

<PieChart data={data} label={({dataEntry})=> dataEntry.value}/>;
```

### 도넛차트 사용법
```javascript
import { PieChart } from 'react-minimal-pie-chart';

const DonutChart = (data) => (
  <PieChart data={data}
   reveal={20} // 퍼센트 치수
   lineWidth={18} // 도넛 두께
   background="#f3f3f3"
   lengthAngle={360}
   rounded
   animate
   label={({dataEntry})=> dataEntry.value} // 이걸 넣으면 data.value를 가져오는 것 같음
   labelStyle={{ fontSize: "26px", fill: "#33333" }}
   labelPosition={0}
   />
);
export default DonutChart;
```