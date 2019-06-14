# 使い方
`
class ViewController: UITabBarController {

    override func viewDidLoad() {
        super.viewDidLoad()
        let ramenStoreModels = AuthRamenServer().getRamenStore()
        for ramenStoreModel in ramenStoreModels {
          print(ramenStoreModel.id)
    }


}
`

# ramenStoreModel
ramenStoreModel(id: Int) -> Array<RamenStoreModel>
idは対応するidを持つ店のみ取得
idは入れなくても使える


* ramenStoreModel.id
* ramenStoreModel.store_name
* ramenStoreModel.longitude
* ramenStoreModel.latitude
* ramenStoreModel.url