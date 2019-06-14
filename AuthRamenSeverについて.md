# 使い方

```
class ViewController: UIViewController {

    override func viewDidLoad() {

        super.viewDidLoad()
        let ramenStoreModels = AuthRamenServer().getRamenStore()
        for ramenStoreModel in ramenStoreModels {
            print(ramenStoreModel.id)
    }
}
```

# ramenStoreModel
ramenStoreModel(id: Int) -> Array<RamenStoreModel>
idは対応するidを持つ店のみ取得
idは入れなくても使える


* ramenStoreModel.id
* ramenStoreModel.store_name
* ramenStoreModel.longitude
* ramenStoreModel.latitude
* ramenStoreModel.url

# StoreDetailModel
getStoreDetail(id :Int? = nil) -> Array<StoreDetailModel>
idは対応するidを持つ店のみ取得
idは入れなくても使える

* storeDetailModel.id
* storeDetailModel.business_hours
* storeDetailModel.address
* storeDetailModel.url
* storeDetailModel.regular_holiday
* storeDetailModel.phone_number
* storeDetailModel.postal_code
* storeDetailModel.ramen_store_id

# RamenModel
getRamen(id :Int? = nil) -> Array<RamenModel>

* ramenModel.id
* ramenModel.name
* ramenModel.price
* ramenModel.taste
* ramenModel.soup
* ramenModel.noodle_type
* ramenModel.ramen_store_id
* ramenModel.url
* ramenModel.picture_url