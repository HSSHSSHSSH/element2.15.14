<template>
  <div>
    <el-cascader v-model="value" :options="treeData" :props="props" filterable clearable @change="handleChange" />
    <el-checkbox v-model="includeSub" @change="handleSwitch">包含子项</el-checkbox>
  </div>
</template>

<script>

const treeData = [
  {
    id: 1,
    title: '根节点 1',
    children: [
      {
        id: 11,
        title: '子节点 1-1',
        children: [
          {
            id: 111,
            title: '子节点 1-1-1',
            children: [
              { id: 1111, title: '子节点 1-1-1-1',   },
              { id: 1112, title: '子节点 1-1-1-2',   }
            ]
          },
          {
            id: 112,
            title: '子节点 1-1-2',
            children: [
              { id: 1121, title: '子节点 1-1-2-1',   }
            ]
          }
        ]
      },
      {
        id: 12,
        title: '子节点 1-2',
        children: [
          {
            id: 121,
            title: '子节点 1-2-1',
          }
        ]
      }
    ]
  },
  {
    id: 2,
    title: '根节点 2',
    children: [
      {
        id: 21,
        title: '子节点 2-1',
        children: [
          { id: 211, title: '子节点 2-1-1',   },
          { id: 212, title: '子节点 2-1-2',   }
        ]
      },
      {
        id: 22,
        title: '子节点 2-2',
      }
    ]
  }
];

console.log(treeData);
export default {
  name: 'ComponentName',
  data() {
    return {
      treeData,
      value: [],
      options: [],
      includeSub: false
    };
  },
  mounted() {
    
  },
  computed: {
    props() {
      console.log('checkStrictl in demooooooo', !this.includeSub);
      return {
        children: 'children',
        multiple: true,
        checkStrictly: !this.includeSub,
        label: 'title',
        value: 'id'
      }
    }
  },
  methods: {
    handleChange(value) {
      console.log('change triggered', value)
    },
    handleSwitch() {
      console.log('switch')
      // this.value = [
      //   [1, 11, 111, 1111],
      //   [1, 11, 111, 1112],
      //   [1, 11, 112, 1121],
      //   [1, 12, 121 ]
      // ]
    }
  }
};
</script>

<style scoped lang="scss"></style>