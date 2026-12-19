<script setup>
  import { ref, reactive, computed, watch } from 'vue'
  import { EditOutlined, CheckOutlined } from '@ant-design/icons-vue';
  import { cloneDeep } from 'lodash-es';
  import {
    NO_IMAGE, dataSource, isLoading, lodingTip, currentItemNo,
    urlClick, openImgDir, selledItem, editInfo,
    listSearch, noPrefixes, addNoPrefix, removeNoPrefix, clearCategoryFilter, clearAllListFilters,
    refDetailFlag, refDetailProductNo, refDetailProduct, openRefDetail,
    conditions, nodes, defaultCondition, conditionName, nodeLabel,
    recordsFor, recordsForCondition, conditionStock, conditionSold, stockedConditions,
    platformName, saveCondition, deleteConditionById, saveListing, deleteListingById,
    variantsOf, variantNameOf, variantTotals, variantColSum, saveProductVariants, variantSaveEvent,
    relistListing, claimListing, fixListingNode, setListingState,
    delistListingNow, relistListingNow,
    taskList,
  } from '../store';
  import HealthCheckPanel from './HealthCheckPanel.vue';
  import { normalizeProductImageUrl } from '../utils/product-image'

  // ---- 自動補充フィルタ（検索結果に重ねる表示フィルタ） ----
  const autoFilter = ref('all')
  const hasAutoRestock = (p) => {
    const recs = recordsFor(p.product_no)
    if (recs.length) return recs.some((r) => r.auto_restock)
    return !!p.auto_restock
  }
  const visibleData = computed(() => {
    if (autoFilter.value === 'auto') return dataSource.value.filter(hasAutoRestock)
    if (autoFilter.value === 'none') return dataSource.value.filter((p) => !hasAutoRestock(p))
    return dataSource.value
  })

  // ---- 全条件クリア（番号・商品名・種類・自動補充を戻して全件再検索） ----
  const onClearAllFilters = () => {
    autoFilter.value = 'all'
    clearAllListFilters()
  }

  const pagination = ref({
    position: ['bottomRight'],
    showTotal: () => `トータル件数： ${visibleData.value.length} 件`
  })

  const compareStrings = (str1, str2) => {
     // 提取字符串中的字母部分
    const letters1 = str1.match(/[a-zA-Z]+/);
    const letters2 = str2.match(/[a-zA-Z]+/);

    // 如果两个字符串都有字母部分
    if (letters1 && letters2) {
        const letter1 = letters1[0];
        const letter2 = letters2[0];

        // 比较字母部分
        if (letter1 !== letter2) {
            return letter1.localeCompare(letter2);
        } else {
            // 如果字母相同，提取数字部分
            const number1 = parseInt(str1.match(/\d+/)[0], 10);
            const number2 = parseInt(str2.match(/\d+/)[0], 10);
            return number1 - number2;
        }
    } else {
        // 如果其中一个字符串没有字母部分，按原顺序排列
        return str1.localeCompare(str2);
    }
  }

  const columns = [
    {
      title: '商品管理番号',
      dataIndex: 'product_no',
      key: 'product_no',
      sorter: {
        compare: (a, b) => compareStrings(a.product_no, b.product_no) ,
        multiple: 1,
      },
      width: 100,
      resizable: true,
    },
    {
      title: '商品写真',
      dataIndex: 'product_img',
      key: 'product_img',
      width: 100,
      height: 100,
      resizable: true,
    },
    {
    title: '商品タイトル',
    dataIndex: 'product_name',
    key: 'product_name',
    width: 240,
      resizable: true,
  },
  {
    title: '商品詳細',
    dataIndex: 'product_content',
    key: 'product_content',
    width: 200,
    resizable: true,
  },
  {
    title: 'Amazon値段',
    dataIndex: 'amazon_price',
    key: 'amazon_price',
    width: 90,
  },
  {
    title: '在庫数',
    key: 'sku',
    dataIndex: 'sku',
    width: 64,
  },
  {
    title: '販売数',
    dataIndex: 'selled_num',
    key: 'selled_num',
    width: 64,
  },
  {
    title: '商品リンク',
    dataIndex: 'amazon_url',
    key: 'amazon_url',
    width: 76,
  },
  {
    title: '参照',
    key: 'refs',
    width: 132,
  },
  {
    title: '備考',
    dataIndex: 'comment',
    key: 'comment',
    width: 200,
  }
  ,
  {
    title: '操作',
    dataIndex: 'do',
    key: 'do',
    width: 174,
  },
  ]

  //用商品名检索
  const onSearchByName = searchValue => {
    listSearch.nameSearch = searchValue
    listSearch.activeFilter = 'name'
    isLoading.value = true
    window.ipcRenderer.send('searchByName', searchValue)
  };

  const onSearchByNo = searchValue => {
    listSearch.searchNo = searchValue
    listSearch.activeFilter = 'no'
    lodingTip.value = "検索中..."
    isLoading.value = true
    window.ipcRenderer.send('searchByNo', searchValue)
  };

  //商品管理番号の種類で絞り込む。種類リストは store の noPrefixes
  //（「種類管理」から追加・削除でき、localStorage に保存される）。
  const options = computed(() => noPrefixes.value.map((p) => ({ value: p, label: p })));
  const filterOption = (input, option) => {
    return option.value.toLowerCase().indexOf(input.toLowerCase()) >= 0;
  };
  const handleChange = searchValue => {
    listSearch.selectedCategory = searchValue
    listSearch.activeFilter = 'category'
    window.ipcRenderer.send('searchBySelectNo', searchValue)
  };

  //種類の追加・削除
  const prefixModalFlag = ref(false);
  const newPrefix = ref('');
  const prefixError = ref('');
  const openPrefixModal = () => {
    newPrefix.value = ''
    prefixError.value = ''
    prefixModalFlag.value = true
  };
  const submitNewPrefix = () => {
    const res = addNoPrefix(newPrefix.value)
    if (res.ok) {
      newPrefix.value = ''
      prefixError.value = ''
    } else {
      prefixError.value = res.error
    }
  };
  const onRemovePrefix = (p) => {
    removeNoPrefix(p)
  };

  //删除提示框
  const deleteAlertFlag = ref(false);
  //删除商品
  const deleteItem = product_no => {
    deleteAlertFlag.value = true
    currentItemNo.value = product_no
  };
  const deleteConfirmed = () => {
    deleteAlertFlag.value = false
    lodingTip.value = "削除中..."
    isLoading.value = true
    window.ipcRenderer.send('deleteItem', currentItemNo.value)
  }

  //入库添加（v0.2.0: 状態を選んで、その状態の在庫を増やす）
  // 规格がある商品は规格も選べる（記録専用: variant_stock を同期するだけ）
  const adjustVariantStock = (product, variantId, condId, delta) => {
    if (!product || !variantId || !condId || !delta) return
    const stock = cloneDeep(product.variant_stock || {})
    if (!stock[variantId]) stock[variantId] = {}
    stock[variantId][condId] = Math.max(0, (Number(stock[variantId][condId]) || 0) + delta)
    saveProductVariants(product.product_no, variantsOf(product), stock)
  }
  let addProductFlag = ref(false);
  let addProductCount = ref(0);
  let addCondId = ref(null);
  let addVariantId = ref('');
  const addProductRec = computed(
    () => dataSource.value.find((p) => p.product_no === currentItemNo.value) || null
  );
  const addProduct = product_no => {
    addProductFlag.value = true
    currentItemNo.value = product_no
    const dc = defaultCondition.value
    addCondId.value = dc ? dc._id : null
    addVariantId.value = ''
  };
  const addProductConfirmed = () => {
    addProductFlag.value = false
    const rec = dataSource.value.find((p) => p.product_no === currentItemNo.value)
    const condId = addCondId.value || (defaultCondition.value && defaultCondition.value._id)
    if (!rec || !condId) return
    const cur = rec.condition_stock ? Number(rec.condition_stock[condId] || 0) : Number(rec.sku || 0)
    let data = { product_no: currentItemNo.value, condition_id: condId, sku: cur + addProductCount.value }
    window.ipcRenderer.send('addProductCount', data)
    adjustVariantStock(rec, addVariantId.value, condId, Number(addProductCount.value) || 0)
    currentItemNo.value = ""
    addProductCount.value = 0
    addVariantId.value = ''
  }

  // ---- v0.2.0: 状態別表示ヘルパー ----
  const mapLines = (map) => {
    if (!map) return []
    return Object.keys(map)
      .filter((id) => Number(map[id] || 0) > 0)
      .map((id) => ({ id, name: conditionName(id), count: Number(map[id]) }))
  };
  const nodeOptions = computed(() => [
    { value: '', label: '未割当（既定プール）' },
    ...nodes.value.map((n) => ({ value: n._id, label: n.name || ('無名（' + String(n._id).slice(0, 6) + '）') })),
  ]);

  // ---- 1件販売（状態→売れた出品→规格の順に選択） ----
  const salePickFlag = ref(false);
  const salePickStep = ref('condition');
  const salePickProductNo = ref('');
  const salePickCondId = ref(null);
  const salePickRecordId = ref(null);
  const salePickVariantId = ref('');
  const salePickProduct = computed(
    () => dataSource.value.find((p) => p.product_no === salePickProductNo.value) || null
  );
  const salePickRecords = computed(() =>
    salePickCondId.value
      ? recordsForCondition(salePickProductNo.value, salePickCondId.value)
      : []
  );
  const salePickVariants = computed(() => variantsOf(salePickProduct.value));
  const variantCountOf = (product, variantId, condId) =>
    Math.max(0, Number(((product && product.variant_stock) || {})[variantId]?.[condId]) || 0);
  // 规格ステップへ: 選んだ出品に规格タグがあれば初期値にする
  const gotoVariantStep = () => {
    const rec = salePickRecords.value.find((r) => r._id === salePickRecordId.value)
    salePickVariantId.value =
      rec && salePickVariants.value.some((v) => v.id === rec.variant_id) ? rec.variant_id : ''
    salePickStep.value = 'variant'
    salePickFlag.value = true
  };
  const doSell = () => {
    selledItem(salePickProductNo.value, salePickCondId.value, salePickRecordId.value)
    adjustVariantStock(salePickProduct.value, salePickVariantId.value, salePickCondId.value, -1)
    salePickVariantId.value = ''
    salePickFlag.value = false
  };
  const onSellClick = (record) => {
    const stocked = stockedConditions(record)
    if (!stocked.length) return
    salePickProductNo.value = record.product_no
    salePickCondId.value = stocked[0].id
    salePickRecordId.value = null
    salePickVariantId.value = ''
    const hasVariants = variantsOf(record).length > 0
    if (stocked.length > 1) {
      salePickStep.value = 'condition'
      salePickFlag.value = true
      return
    }
    // 状態が1つでも、その状態の出品レコードが複数あれば売れた出品を選ぶ
    const recs = recordsForCondition(record.product_no, stocked[0].id)
    if (recs.length > 1) {
      salePickStep.value = 'record'
      salePickRecordId.value = recs[0]._id
      salePickFlag.value = true
    } else {
      salePickRecordId.value = recs.length === 1 ? recs[0]._id : null
      if (hasVariants) gotoVariantStep()
      else doSell()
    }
  };
  const confirmSalePick = () => {
    if (salePickStep.value === 'condition') {
      const recs = salePickRecords.value
      if (recs.length > 1) {
        salePickRecordId.value = recs[0]._id
        salePickStep.value = 'record'
        return
      }
      salePickRecordId.value = recs.length === 1 ? recs[0]._id : null
      if (salePickVariants.value.length) return gotoVariantStep()
      return doSell()
    }
    if (salePickStep.value === 'record') {
      if (salePickVariants.value.length) return gotoVariantStep()
      return doSell()
    }
    doSell()
  };

  // ---- 状態管理モーダル ----
  const condMgrFlag = ref(false);
  const condDrafts = reactive({});
  const newCondName = ref('');
  const openConditionManager = () => {
    conditions.value.forEach((c) => { condDrafts[c._id] = c.name })
    newCondName.value = ''
    condMgrFlag.value = true
  };
  // モーダルを開いた後に追加された状態は下書きが無いと空欄に見えるため、
  // 未登録の下書きだけを随時補う（編集中の下書きは上書きしない）。
  watch(conditions, (list) => {
    list.forEach((c) => {
      if (!(c._id in condDrafts)) condDrafts[c._id] = c.name
    })
  });
  const saveCondRename = (c) => {
    const name = String(condDrafts[c._id] || '').trim()
    if (name && name !== c.name) saveCondition({ id: c._id, name })
  };
  const addCond = () => {
    const name = newCondName.value.trim()
    if (!name) return
    saveCondition({ name })
    newCondName.value = ''
  };
  const removeCond = (c) => {
    deleteConditionById(c._id)
  };

  // ---- 出品レコード編集モーダル ----
  // 出品状態の表示名。出品中はタグに付けない（従来表示のまま）。
  const LISTING_STATE_LABELS = { sold: '販売済', unlisted: '未出品', unknown: '要確認', paused: '一時停止' };
  const listingStateLabel = (r) =>
    r && r.listing_state && r.listing_state !== 'live'
      ? LISTING_STATE_LABELS[r.listing_state] || ''
      : '';
  // 状態は通常イベントで自動更新されるが、ズレたときは手動でも直せる
  // ようにセレクトから直接選べるようにする（変更すると下架判定も走る）。
  const LISTING_STATE_OPTIONS = [
    { value: 'live', label: '状態：出品中' },
    { value: 'sold', label: '状態：販売済' },
    { value: 'unlisted', label: '状態：未出品' },
    { value: 'paused', label: '状態：一時停止' },
    { value: 'unknown', label: '状態：要確認' },
  ];
  // ---- 参照詳細のツリー表示 ----
  // 状態ブランチは折りたためる。既定は全展開。
  const collapsedConds = ref({});
  const toggleCond = (id) => {
    collapsedConds.value = { ...collapsedConds.value, [id]: !collapsedConds.value[id] };
  };
  // レコードの丸印: エラー=赤、一時停止=橙、販売済/未出品=灰、
  // それ以外は従来タグ色と同じく自動補充 ON=緑 / OFF=青。
  const recordDotColor = (r) => {
    if (r.error) return '#ff4d4f';
    if (r.listing_state === 'paused') return '#fa8c16';
    if (r.listing_state === 'sold' || r.listing_state === 'unlisted') return '#b6bcc6';
    return r.auto_restock ? '#52c41a' : '#2e6be6';
  };
  const refTotalStock = computed(() =>
    conditions.value.reduce((sum, c) => sum + conditionStock(refDetailProduct.value, c._id), 0)
  );
  const refTotalSold = computed(() =>
    conditions.value.reduce((sum, c) => sum + conditionSold(refDetailProduct.value, c._id), 0)
  );
  // 参照ツリーに出す状態は「レコードあり / 在庫あり / 販売あり」のものだけ。
  // 空の状態は出さない（追加は上部の「レコード追加」から状態を選んで行う）。
  const visibleRefConditions = computed(() => {
    const p = refDetailProduct.value;
    if (!p) return [];
    return conditions.value.filter(
      (c) =>
        recordsForCondition(p.product_no, c._id).length > 0 ||
        conditionStock(p, c._id) > 0 ||
        conditionSold(p, c._id) > 0
    );
  });
  const conditionOptions = computed(() =>
    conditions.value.map((c) => ({ value: c._id, label: c.name }))
  );
  // 手動下架の未処理エントリがある商品は行に印を出す。
  const hasManualDelist = (productNo) =>
    (taskList.value || []).some(
      (t) => t.type === 'manual-delist' && t.status === 'manual' && t.product_no === productNo
    );
  // ---- 规格 (v0.3.29): 商品ごとの规格×状態マトリクス。記録専用 ----
  const variantEdit = reactive({});
  const variantEditFor = (record) => {
    if (!variantEdit[record.product_no]) {
      const stock = {};
      for (const v of variantsOf(record)) {
        stock[v.id] = { ...((record.variant_stock || {})[v.id] || {}) };
      }
      variantEdit[record.product_no] = {
        variants: variantsOf(record).map((v) => ({ id: v.id, name: v.name })),
        stock,
      };
    }
    return variantEdit[record.product_no];
  };
  const addVariantRow = (record) => {
    const ve = variantEditFor(record);
    const id = 'var-' + Date.now().toString(36) + Math.random().toString(36).slice(2, 8);
    ve.variants.push({ id, name: '' });
    ve.stock[id] = {};
  };
  const removeVariantRow = (record, variantId) => {
    const ve = variantEditFor(record);
    ve.variants = ve.variants.filter((v) => v.id !== variantId);
    delete ve.stock[variantId];
  };
  const variantRowTotal = (ve, variantId) =>
    Object.values(ve.stock[variantId] || {}).reduce((a, n) => a + Math.max(0, Number(n) || 0), 0);
  const variantEditColSum = (ve, condId) =>
    ve.variants.reduce((a, v) => a + Math.max(0, Number((ve.stock[v.id] || {})[condId]) || 0), 0);
  const saveVariants = (record) => {
    const ve = variantEditFor(record);
    const variants = ve.variants
      .map((v) => ({ id: v.id, name: String(v.name || '').trim() }))
      .filter((v) => v.name);
    const stock = {};
    for (const v of variants) stock[v.id] = { ...(ve.stock[v.id] || {}) };
    // 楽観更新はしない。結果は variantSaveEvent で受け取り、
    // 成功時は正規化済みデータへ、失敗時は保存前の状態へ戻す。
    saveProductVariants(record.product_no, variants, stock);
  };
  watch(variantSaveEvent, (ev) => {
    if (!ev || !ev.product_no) return;
    if (ev.ok) {
      variantEdit[ev.product_no] = {
        variants: (ev.variants || []).map((v) => ({ id: v.id, name: v.name })),
        stock: cloneDeep(ev.variant_stock || {}),
      };
    } else {
      delete variantEdit[ev.product_no];
    }
  });
  const variantOptionsFor = (product) => [
    { value: '', label: '未設定' },
    ...variantsOf(product).map((v) => ({ value: v.id, label: v.name })),
  ];
  const listingEditFlag = ref(false);
  const listingEdit = reactive({
    id: null, product_no: '', condition_id: null, platform: 'mercari',
    listing: '', node_id: '', auto_restock: true, auto_delist: false, quota: null,
    listing_state: 'live', variant_id: '',
  });
  const openListingEdit = (record, conditionId) => {
    if (record) {
      listingEdit.id = record._id
      listingEdit.product_no = record.product_no
      listingEdit.condition_id = record.condition_id
      listingEdit.platform = record.platform
      listingEdit.listing = record.listing_url || record.listing_id || ''
      listingEdit.node_id = record.node_id || ''
      listingEdit.auto_restock = !!record.auto_restock
      listingEdit.auto_delist = !!record.auto_delist
      listingEdit.quota = record.quota != null ? record.quota : null
      listingEdit.variant_id = record.variant_id || ''
    } else {
      listingEdit.id = null
      listingEdit.product_no = refDetailProductNo.value
      listingEdit.condition_id =
        conditionId ||
        (conditions.value.find((c) => c.isDefault) || conditions.value[0] || {})._id ||
        null
      listingEdit.listing_state = 'live'
      listingEdit.platform = 'mercari'
      listingEdit.listing = ''
      listingEdit.node_id = ''
      listingEdit.auto_restock = true
      listingEdit.auto_delist = false
      listingEdit.quota = null
      listingEdit.variant_id = ''
    }
    listingEditFlag.value = true
  };
  const submitListingEdit = () => {
    saveListing({
      id: listingEdit.id || undefined,
      product_no: listingEdit.product_no,
      condition_id: listingEdit.condition_id,
      platform: listingEdit.platform,
      listing: listingEdit.listing,
      node_id: listingEdit.node_id || '',
      auto_restock: listingEdit.auto_restock,
      auto_delist: listingEdit.auto_delist,
      quota: listingEdit.quota === '' ? null : listingEdit.quota,
      variant_id: listingEdit.variant_id || null,
      listing_state: listingEdit.id ? undefined : listingEdit.listing_state,
    })
    listingEditFlag.value = false
  };
  const delListingFlag = ref(false);
  const delListingTarget = ref(null);
  const askDeleteListing = (record) => {
    delListingTarget.value = record
    delListingFlag.value = true
  };
  const confirmDeleteListing = () => {
    if (delListingTarget.value) deleteListingById(delListingTarget.value._id)
    delListingFlag.value = false
    delListingTarget.value = null
  };

  //编辑备注
  const editableData = reactive({});
  const editComment = product_no => {
    for (let i = 0; i < dataSource.value.length; i++) {
      if (dataSource.value[i].product_no === product_no) {
        editableData[product_no] = { product_no: product_no, comment: cloneDeep(dataSource.value[i].comment) }
        break;
      }
    }
  };
  const saveComment = product_no => {
    for (let i = 0; i < dataSource.value.length; i++) {
      if (dataSource.value[i].product_no === product_no) {
        dataSource.value[i].comment = editableData[product_no].comment
        break;
      }
    }
    let data = { product_no: product_no, comment: editableData[product_no].comment }
    window.ipcRenderer.send('saveComment', data)
    delete editableData[product_no];
  };
</script>

<template>
  <div class="toolbar">
    <a-select
      show-search
      allow-clear
      placeholder="商品管理番号種類"
      style="width: 190px"
      :options="options"
      :filter-option="filterOption"
      v-model:value="listSearch.selectedCategory"
      @select="handleChange"
      @clear="clearCategoryFilter"
    ></a-select>
    <a-button @click="openPrefixModal">種類管理</a-button>
    <a-button @click="openConditionManager">状態管理</a-button>
    <a-input-search
      v-model:value="listSearch.searchNo"
      placeholder="番号を入力"
      style="width: 210px"
      enter-button
      @search="onSearchByNo"
    />
    <a-input-search
      v-model:value="listSearch.nameSearch"
      placeholder="商品名を入力"
      style="width: 210px"
      enter-button
      @search="onSearchByName"
    />
    <a-select
      v-model:value="autoFilter"
      style="width: 170px"
      :options="[
        { value: 'all', label: '自動補充：すべて' },
        { value: 'auto', label: '自動補充：あり' },
        { value: 'none', label: '自動補充：なし' },
      ]"
    ></a-select>
    <a-button @click="onClearAllFilters">条件クリア</a-button>
  </div>

  <HealthCheckPanel />

  <a-table :dataSource="visibleData" :columns="columns" rowKey="product_no" :pagination="pagination" :scroll="{ x: 1440 }">
    <template #expandedRowRender="{ record }">
      <div class="expanded">
        <div class="expanded-name">{{ record.product_name }}</div>
        <div style="white-space: pre-line;">{{ record.product_content }}</div>
        <div class="variant-box">
          <div class="variant-head">
            <span class="variant-title">规格</span>
            <a-button size="small" @click="addVariantRow(record)">规格追加</a-button>
            <a-button size="small" type="primary" @click="saveVariants(record)">保存</a-button>
          </div>
          <table v-if="variantEditFor(record).variants.length" class="variant-table">
            <thead>
              <tr>
                <th>规格</th>
                <th v-for="c in conditions" :key="c._id">{{ c.name }}</th>
                <th>合計</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="v in variantEditFor(record).variants" :key="v.id">
                <td><a-input v-model:value="v.name" size="small" placeholder="例：L" style="width: 90px" /></td>
                <td v-for="c in conditions" :key="c._id">
                  <a-input-number v-model:value="variantEditFor(record).stock[v.id][c._id]" size="small" :min="0" style="width: 64px" />
                </td>
                <td>{{ variantRowTotal(variantEditFor(record), v.id) }}</td>
                <td><a-button size="small" type="text" danger @click="removeVariantRow(record, v.id)">削除</a-button></td>
              </tr>
              <tr class="variant-foot">
                <td>合計</td>
                <td
                  v-for="c in conditions"
                  :key="c._id"
                  :class="{ 'variant-mismatch': variantEditColSum(variantEditFor(record), c._id) !== conditionStock(record, c._id) }"
                >{{ variantEditColSum(variantEditFor(record), c._id) }}<span class="variant-stock-ref"> / 在庫{{ conditionStock(record, c._id) }}</span></td>
                <td></td>
                <td></td>
              </tr>
            </tbody>
          </table>
          <div v-else class="variant-empty">规格未設定（サイズ等の规格がある商品だけ追加してください）</div>
        </div>
      </div>
    </template>
    <template #expandColumnTitle>
      <span style="color: #9aa1ad">詳細</span>
    </template>

    <template #bodyCell="{ column, record }">
      <template v-if="column.key === 'amazon_url'">
        <a class="link" @click="urlClick(record.amazon_url)">リンク</a>
      </template>
      <template v-else-if="column.key === 'product_img'">
        <a-image :width="84" :src="normalizeProductImageUrl(record.product_img, record.product_img_dir)" class="thumb" :fallback="NO_IMAGE" />
      </template>
      <template v-else-if="column.key === 'product_name'">
        <span class="name-cell">{{ record.product_name.substr(0, 60) }}</span>
      </template>
      <template v-else-if="column.key === 'product_content'">
        <span class="content-cell">{{ record.product_content.substr(0, 40).concat("...") }}</span>
      </template>
      <template v-else-if="column.key === 'sku'">
        <a-tag v-if="record.sku == 0" color="red">SOLD OUT</a-tag>
        <template v-else>
          <span class="stock-num">{{ record.sku }}</span>
          <div v-if="mapLines(record.condition_stock).length > 1" class="stock-lines">
            <div v-for="l in mapLines(record.condition_stock)" :key="l.id">{{ l.name }} {{ l.count }}</div>
          </div>
        </template>
        <div v-if="variantTotals(record).length" class="stock-lines">
          <div v-for="t in variantTotals(record)" :key="t.id">{{ t.name }}×{{ t.total }}</div>
        </div>
      </template>
      <template v-else-if="column.key === 'selled_num'">
        <span>{{ record.selled_num }}</span>
        <div v-if="mapLines(record.condition_sold).length > 1" class="stock-lines">
          <div v-for="l in mapLines(record.condition_sold)" :key="l.id">{{ l.name }} {{ l.count }}</div>
        </div>
      </template>
      <template v-else-if="column.key === 'do'">
        <div class="ops">
          <div class="ops-row">
            <a-button v-if="record.sku != 0" size="small" @click="onSellClick(record)">1件販売</a-button>
            <a-button size="small" @click="addProduct(record.product_no)">入荷</a-button>
          </div>
          <div class="ops-row">
            <a-button type="text" size="small" @click="openImgDir(record.product_img_dir)">写真</a-button>
            <a-button type="text" size="small" @click="editInfo(record.product_no)">編集</a-button>
            <a-button type="text" size="small" danger @click="deleteItem(record.product_no)">削除</a-button>
          </div>
        </div>
      </template>
      <template v-else-if="column.key === 'refs'">
        <div class="refs-cell" title="クリックで参照詳細" @click="openRefDetail(record.product_no)">
          <template v-if="recordsFor(record.product_no).length">
            <a-tag
              v-for="r in recordsFor(record.product_no)"
              :key="r._id"
              :color="r.error ? 'red' : (r.auto_restock ? 'green' : 'blue')"
            >{{ platformName(r.platform) }}{{ r.error ? ' エラー' : (r.auto_restock ? ' 自動' : '') }}{{ listingStateLabel(r) ? ' ' + listingStateLabel(r) : '' }}{{ r.node_id ? ' ·' + nodeLabel(r.node_id) : '' }}{{ variantNameOf(record, r.variant_id) ? ' ·' + variantNameOf(record, r.variant_id) : '' }}</a-tag>
            <a-tag v-if="hasManualDelist(record.product_no)" color="red">手動下架</a-tag>
          </template>
          <span v-else class="ref-none">未設定</span>
        </div>
      </template>
      <template v-else-if="column.key === 'comment'">
        <div class="editable-cell">
          <div v-if="editableData[record.product_no]" class="editable-cell-input-wrapper">
            <a-textarea v-model:value="editableData[record.product_no].comment" allow-clear />
            <CheckOutlined class="editable-cell-icon-check" @click="saveComment(record.product_no)" />
          </div>
          <div v-else class="editable-cell-text-wrapper">
            <span style="white-space: pre-line;">{{ record.comment || ' ' }}</span>
            <EditOutlined class="editable-cell-icon" @click="editComment(record.product_no)" />
          </div>
        </div>
      </template>
    </template>
  </a-table>

  <a-modal v-model:open="deleteAlertFlag" title="削除確認" @ok="deleteConfirmed">
    <p>削除してよろしいですか。</p>
  </a-modal>
  <a-modal v-model:open="addProductFlag" title="商品入库" @ok="addProductConfirmed">
    <a-form layout="vertical">
      <a-form-item label="状態">
        <a-select
          v-model:value="addCondId"
          style="width: 100%"
          :options="conditions.map((c) => ({ value: c._id, label: c.name + (c.isDefault ? '（既定）' : '') }))"
        />
      </a-form-item>
      <a-form-item v-if="variantsOf(addProductRec).length" label="规格">
        <a-select
          v-model:value="addVariantId"
          style="width: 100%"
          :options="[{ value: '', label: '未指定' }, ...variantsOf(addProductRec).map((v) => ({ value: v.id, label: v.name }))]"
        />
      </a-form-item>
      <a-form-item label="入荷数">
        <a-input-number v-model:value="addProductCount" style="width: 100%" />
      </a-form-item>
    </a-form>
  </a-modal>
  <a-modal v-model:open="prefixModalFlag" title="商品管理番号の種類管理" :footer="null">
    <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px;">
      <a-tag v-for="p in noPrefixes" :key="p" closable @close.prevent="onRemovePrefix(p)">{{ p }}</a-tag>
      <span v-if="!noPrefixes.length" style="color: #999;">種類が登録されていません</span>
    </div>
    <div style="display: flex; gap: 8px;">
      <a-input v-model:value="newPrefix" placeholder="追加する種類（英字のみ、例：AY）" @pressEnter="submitNewPrefix" />
      <a-button type="primary" @click="submitNewPrefix">追加</a-button>
    </div>
    <div v-if="prefixError" style="color: #ff4d4f; margin-top: 8px;">{{ prefixError }}</div>
    <p style="color: #999; margin-top: 12px;">※ タグの × で削除できます。削除した種類で絞り込み中だった場合は絞り込みが解除されます。追加・削除は自動で保存されます。</p>
  </a-modal>
  <a-modal v-model:open="refDetailFlag" :title="'参照詳細（' + refDetailProductNo + '）'" :footer="null" width="820px">
    <template v-if="refDetailProduct">
      <p style="color: #999; margin-top: 0;">状態ごとに在庫と出品レコード（プラットフォーム × ブラウザ）を管理します。</p>
      <div class="ref-tree">
        <div class="tree-root">
          <span>{{ refDetailProduct.product_no }} {{ refDetailProduct.product_name }}</span>
        </div>
        <div class="tree-root-sub">
          <span class="ref-detail-stock">総在庫 {{ refTotalStock }} / 総販売 {{ refTotalSold }}</span>
          <a-button size="small" type="primary" style="margin-left: auto;" @click="openListingEdit(null)">レコード追加</a-button>
        </div>
        <div v-if="visibleRefConditions.length" class="tree-children">
          <div v-for="cond in visibleRefConditions" :key="cond._id" class="tree-cond">
            <div class="tree-cond-row">
              <a-button size="small" type="text" class="tree-toggle" @click="toggleCond(cond._id)">{{ collapsedConds[cond._id] ? '▸' : '▾' }}</a-button>
              <span class="ref-detail-name">
                {{ cond.name }}
                <a-tag v-if="cond.isDefault" color="default">既定</a-tag>
              </span>
              <span class="ref-detail-stock">在庫 {{ conditionStock(refDetailProduct, cond._id) }} / 販売 {{ conditionSold(refDetailProduct, cond._id) }}</span>
            </div>
            <div v-if="!collapsedConds[cond._id]" class="tree-children">
              <div
                v-for="r in recordsForCondition(refDetailProduct.product_no, cond._id)"
                :key="r._id"
                class="tree-rec"
              >
                <div class="rec-main">
                  <span class="rec-dot" :style="{ background: recordDotColor(r) }"></span>
                  <span class="rec-plat">{{ platformName(r.platform) }}</span>
                  <span class="rec-meta">{{ nodeLabel(r.node_id) }}</span>
                  <a class="link" @click="urlClick(r.listing_url)">{{ r.listing_id }}</a>
                  <span class="rec-chip">状態 <b>{{ listingStateLabel(r) || '出品中' }}</b></span>
                  <span v-if="variantNameOf(refDetailProduct, r.variant_id)" class="rec-chip">规格 <b>{{ variantNameOf(refDetailProduct, r.variant_id) }}</b></span>
                  <span class="rec-chip">配額 <b>{{ r.quota != null ? r.quota : '無制限' }}</b></span>
                  <span class="rec-chip">販売 <b>{{ r.sold_count || 0 }}</b></span>
                  <span class="rec-chip">補充 <b>{{ r.auto_restock ? 'ON' : 'OFF' }}</b></span>
                  <span class="rec-chip">下架 <b>{{ r.auto_delist ? 'ON' : 'OFF' }}</b></span>
                  <span v-if="r.state_at" class="rec-meta">{{ String(r.state_at).slice(0, 16).replace('T', ' ') }} 確認</span>
                </div>
                <div v-if="r.error" class="rec-error">エラー：{{ r.error }}</div>
                <div class="rec-ops">
                  <a-button size="small" @click="openListingEdit(r)">編集</a-button>
                  <a-button
                    size="small"
                    :disabled="conditionStock(refDetailProduct, cond._id) <= 0"
                    @click="relistListing(r._id)"
                  >補充出品</a-button>
                  <a-popconfirm
                    v-if="r.listing_id && r.listing_state === 'live'"
                    :title="r.platform === 'yahoo' ? 'この出品を取り消しますか？（元に戻せません）' : 'この出品を一時停止しますか？'"
                    ok-text="下架する"
                    cancel-text="キャンセル"
                    @confirm="delistListingNow(r._id)"
                  >
                    <a-button size="small">下架</a-button>
                  </a-popconfirm>
                  <a-button
                    v-if="r.listing_state !== 'live' && (r.listing_url || r.listing_id)"
                    size="small"
                    @click="relistListingNow(r._id)"
                  >再上架</a-button>
                  <a-button v-if="!r.node_id || (r.listing_id && r.listing_state !== 'live')" size="small" @click="claimListing(r._id)">所有権を確認</a-button>
                  <a-select
                    size="small"
                    style="width: 150px"
                    :value="r.node_id || ''"
                    :options="nodeOptions"
                    @change="(v) => fixListingNode(r._id, v)"
                  />
                  <a-select
                    size="small"
                    style="width: 130px"
                    :value="r.listing_state || 'live'"
                    :options="LISTING_STATE_OPTIONS"
                    @change="(v) => setListingState(r._id, v)"
                  />
                  <a-button size="small" danger @click="askDeleteListing(r)">削除</a-button>
                </div>
              </div>
              <div v-if="!recordsForCondition(refDetailProduct.product_no, cond._id).length" class="tree-empty">レコードなし</div>
            </div>
          </div>
        </div>
        <div v-else class="tree-empty-note">レコードも在庫もありません。「レコード追加」から登録できます。</div>
      </div>
    </template>
  </a-modal>

  <a-modal v-model:open="salePickFlag" :title="salePickStep === 'condition' ? '販売する状態を選択' : salePickStep === 'variant' ? '売れた规格を選択' : '売れた出品を選択'" @ok="confirmSalePick">
    <a-radio-group v-if="salePickStep === 'condition' && salePickProduct" v-model:value="salePickCondId" style="display: flex; flex-direction: column; gap: 8px;">
      <a-radio v-for="c in stockedConditions(salePickProduct)" :key="c.id" :value="c.id">
        {{ c.name }}（在庫 {{ c.count }}）
      </a-radio>
    </a-radio-group>
    <template v-else-if="salePickStep === 'variant'">
      <a-radio-group v-model:value="salePickVariantId" style="display: flex; flex-direction: column; gap: 8px;">
        <a-radio v-for="v in salePickVariants" :key="v.id" :value="v.id">
          {{ v.name }}（{{ conditionName(salePickCondId) }} 記録 {{ variantCountOf(salePickProduct, v.id, salePickCondId) }}）
        </a-radio>
        <a-radio value="">未指定（规格の記録は変えない）</a-radio>
      </a-radio-group>
      <p style="color: #8a919c; font-size: 12px; margin-top: 8px;">规格は記録専用です。在庫の引き落としと下架判定は状態の在庫だけで行います。</p>
    </template>
    <template v-else>
      <a-radio-group v-model:value="salePickRecordId" style="display: flex; flex-direction: column; gap: 8px;">
        <a-radio v-for="r in salePickRecords" :key="r._id" :value="r._id">
          {{ platformName(r.platform) }} {{ r.listing_id }}（{{ nodeLabel(r.node_id) }}）<span v-if="variantNameOf(salePickProduct, r.variant_id)"> · {{ variantNameOf(salePickProduct, r.variant_id) }}</span><span v-if="!r.auto_restock"> ※自動補充OFF</span>
        </a-radio>
      </a-radio-group>
      <p style="color: #8a919c; font-size: 12px; margin-top: 8px;">売れたのは1点だけです。補充されるのは、ここで選んだ出品だけです。</p>
    </template>
  </a-modal>

  <a-modal v-model:open="condMgrFlag" title="状態管理" :footer="null">
    <div v-for="c in conditions" :key="c._id" class="cond-row">
      <a-input v-model:value="condDrafts[c._id]" style="flex: 1" />
      <a-tag v-if="c.isDefault" color="default">既定</a-tag>
      <a-button size="small" @click="saveCondRename(c)">保存</a-button>
      <a-button size="small" danger :disabled="c.isDefault" @click="removeCond(c)">削除</a-button>
    </div>
    <div style="display: flex; gap: 8px; margin-top: 12px;">
      <a-input v-model:value="newCondName" placeholder="新しい状態（例：九成新）" @pressEnter="addCond" />
      <a-button type="primary" @click="addCond">追加</a-button>
    </div>
    <p style="color: #999; margin-top: 12px;">※ 名前の変更は表示だけに効きます。在庫やレコードがある状態、既定の状態は削除できません。</p>
  </a-modal>

  <a-modal
    v-model:open="listingEditFlag"
    :title="listingEdit.id ? 'レコード編集' : 'レコード追加'"
    @ok="submitListingEdit"
  >
    <a-form layout="vertical">
      <a-form-item label="プラットフォーム">
        <a-select
          v-model:value="listingEdit.platform"
          :disabled="!!listingEdit.id"
          :options="[{ value: 'mercari', label: 'メルカリ' }, { value: 'yahoo', label: 'ヤフオク' }]"
        />
      </a-form-item>
      <a-form-item v-if="!listingEdit.id" label="状態">
        <a-select v-model:value="listingEdit.condition_id" :options="conditionOptions" />
      </a-form-item>
      <a-form-item v-if="variantsOf(refDetailProduct).length" label="规格">
        <a-select v-model:value="listingEdit.variant_id" :options="variantOptionsFor(refDetailProduct)" />
      </a-form-item>
      <a-form-item label="商品リンクまたはID">
        <a-input v-model:value="listingEdit.listing" placeholder="例：https://jp.mercari.com/item/m12345678901 / w123456789" />
      </a-form-item>
      <a-form-item label="ノード（ブラウザ）">
        <a-select v-model:value="listingEdit.node_id" :options="nodeOptions" />
      </a-form-item>
      <a-form-item v-if="!listingEdit.id" label="出品状態（売れたリンクの保存用は「販売済」）">
        <a-select
          v-model:value="listingEdit.listing_state"
          :options="[
            { value: 'live', label: '出品中' },
            { value: 'sold', label: '販売済' },
            { value: 'unlisted', label: '未出品' },
            { value: 'paused', label: '一時停止' },
            { value: 'unknown', label: '要確認' },
          ]"
        />
      </a-form-item>
      <a-form-item label="自動補充">
        <a-switch v-model:checked="listingEdit.auto_restock" />
      </a-form-item>
      <a-form-item label="自動下架">
        <a-switch v-model:checked="listingEdit.auto_delist" />
        <span style="margin-left: 8px; color: #8a919c; font-size: 12px;">在庫より出品が多くなったら古い順に自動で下架（メルカリは削除 / ヤフオクは取消し、入札時は手動）</span>
      </a-form-item>
      <a-form-item label="配額（このレコードが売れる上限、空欄＝無制限）">
        <a-input-number v-model:value="listingEdit.quota" style="width: 100%" :min="0" placeholder="無制限" />
      </a-form-item>
    </a-form>
  </a-modal>

  <a-modal v-model:open="delListingFlag" title="レコード削除確認" @ok="confirmDeleteListing">
    <p>この出品レコードを削除してよろしいですか。（プラットフォーム側の出品は削除されません）</p>
  </a-modal>
</template>

<style lang="less" scoped>
.toolbar {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin: 8px 0 14px;
}
.link {
  color: #2e6be6;
  cursor: pointer;
}
.thumb {
  :deep(img) {
    border-radius: 6px;
    border: 1px solid #eceef1;
    object-fit: cover;
  }
}
.name-cell {
  font-weight: 500;
  color: #1f2329;
}
.content-cell {
  color: #5f6672;
}
.stock-num {
  font-weight: 600;
}
.ops {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.ops-row {
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
  align-items: center;
}
.expanded {
  padding: 2px 8px;
}
.expanded-name {
  font-weight: 600;
  margin-bottom: 6px;
}
.ref-cell {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.ref-tags {
  display: flex;
  gap: 4px;
}
.ref-none {
  color: #b6bcc6;
}
.refs-cell {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  cursor: pointer;
}
.ref-detail-block {
  padding: 10px 0;
  border-bottom: 1px solid #f0f0f0;
}
.ref-detail-block:last-child {
  border-bottom: none;
}
.ref-detail-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
}
.ref-detail-name {
  font-weight: 600;
}
.ref-detail-line {
  margin: 2px 0;
  word-break: break-all;
}
.variant-box {
  margin-top: 12px;
  border-top: 1px dashed #e5e8ee;
  padding-top: 10px;
}
.variant-head {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}
.variant-title {
  font-weight: 600;
}
.variant-table {
  border-collapse: collapse;
  font-size: 12px;
}
.variant-table th,
.variant-table td {
  padding: 3px 6px;
  text-align: left;
  vertical-align: middle;
}
.variant-foot td {
  border-top: 1px solid #e5e8ee;
  color: #5b6472;
}
.variant-mismatch {
  color: #cf1322;
  font-weight: 600;
}
.variant-stock-ref {
  color: #9aa1ad;
  font-weight: 400;
}
.variant-empty {
  color: #9aa1ad;
  font-size: 12px;
}
.stock-lines {
  font-size: 11px;
  color: #8a919c;
  line-height: 1.5;
}
.ref-detail-stock {
  color: #5f6672;
  font-size: 12px;
}
.tree-root {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 600;
  padding: 2px 0 0;
}
.tree-root-sub {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 2px 0 8px;
}
.tree-empty-note {
  color: #b6bcc6;
  padding: 6px 0 2px;
}
.tree-children {
  margin-left: 9px;
  border-left: 1px solid #e5e7eb;
  padding-left: 16px;
}
.tree-cond {
  position: relative;
  padding: 6px 0 2px;
}
.tree-cond::before,
.tree-rec::before,
.tree-empty::before {
  content: '';
  position: absolute;
  left: -16px;
  top: 18px;
  width: 14px;
  border-top: 1px solid #e5e7eb;
}
.tree-cond-row {
  display: flex;
  align-items: center;
  gap: 8px;
}
.tree-toggle {
  padding: 0 4px;
  min-width: 22px;
}
.tree-rec {
  position: relative;
  padding: 8px 10px;
  margin: 6px 0;
  border: 1px solid #eceef1;
  border-radius: 8px;
}
.tree-empty {
  position: relative;
  color: #b6bcc6;
  padding: 4px 0;
}
.rec-plat {
  font-weight: 600;
}
.rec-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex: none;
  display: inline-block;
}
.rec-chip {
  font-size: 11px;
  padding: 0 5px;
  border-radius: 4px;
  background: #f4f6f8;
  color: #5f6672;
}
.rec-chip b {
  color: #1f2329;
  font-weight: 600;
}
.rec-row {
  padding: 8px 10px;
  margin: 6px 0;
  border: 1px solid #eceef1;
  border-radius: 8px;
}
.rec-main {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}
.rec-meta {
  color: #5f6672;
  font-size: 12px;
}
.rec-error {
  color: #ff4d4f;
  font-size: 12px;
  margin-top: 4px;
  word-break: break-all;
}
.rec-ops {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  align-items: center;
  margin-top: 8px;
}
.cond-row {
  display: flex;
  gap: 8px;
  align-items: center;
  margin-bottom: 8px;
}
.editable-cell {
  position: relative;

  .editable-cell-input-wrapper,
  .editable-cell-text-wrapper {
    padding-right: 24px;
  }

  .editable-cell-text-wrapper {
    padding: 5px 24px 5px 5px;
  }

  .editable-cell-icon,
  .editable-cell-icon-check {
    position: absolute;
    right: 0;
    width: 20px;
    cursor: pointer;
  }

  .editable-cell-icon {
    margin-top: 4px;
    display: none;
  }

  .editable-cell-icon-check {
    line-height: 28px;
  }

  .editable-cell-icon:hover,
  .editable-cell-icon-check:hover {
    color: #2e6be6;
  }

  .editable-add-btn {
    margin-bottom: 8px;
  }
}
.editable-cell:hover .editable-cell-icon {
  display: inline-block;
}
</style>
