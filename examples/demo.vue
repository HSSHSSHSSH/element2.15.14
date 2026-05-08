<template>
  <div>
    <el-cascader v-model="value" :options="options" :props="props" @change="handleChange"/>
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
              { id: 1111, title: '子节点 1-1-1-1', children: [] },
              { id: 1112, title: '子节点 1-1-1-2', children: [] }
            ]
          },
          {
            id: 112,
            title: '子节点 1-1-2',
            children: [
              { id: 1121, title: '子节点 1-1-2-1', children: [] }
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
            children: []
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
          { id: 211, title: '子节点 2-1-1', children: [] },
          { id: 212, title: '子节点 2-1-2', children: [] }
        ]
      },
      {
        id: 22,
        title: '子节点 2-2',
        children: []
      }
    ]
  }
];

console.log(treeData);
export default {
  name: 'ComponentName',
  data() {
    return {
      value: [],
      options: [],
      props: {
        children: 'children',
        multiple: true,
        checkStrictly: false,
        lazy: true,
        lazyLoad: this.handleLazyLoad,
        checkedExtend: true
      }
    };
  },
  methods: {
    handleLazyLoad(node, resolve) {
      if(node.root) {
        resolve(treeData.map((item, index) => ({value: item.id, label: item.title, indexPath: [index], leaf: !(item.children && item.children.length)})));
      } else {
        const nodeInTree = this.getTargetNodeInTree(node.data.indexPath, treeData);
        resolve(nodeInTree.children.map((item, index) => ({value: item.id, label: item.title, indexPath: [ ...nodeInTree.indexPath,index], leaf: !(item.children && item.children.length)})));
      }
    },
    getTargetNodeInTree(indexPath, tree) {
      let node = null;
      const pathClone = JSON.parse(JSON.stringify(indexPath));
      while(pathClone.length) {
        const index = pathClone.shift();
        if(node) {
          node = node.children[index];
        } else {
          node = tree[index];
        }
      }
      return {
        ...node,
        indexPath
      }
    },
    handleChange(value) {
      console.log('change triggered', value)
    }
  }
};
</script>

<style scoped lang="scss">
</style>